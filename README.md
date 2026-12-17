# Mirror Netcode on Edgegap

![Add Edgegap dedicated game servers to Mirror Networking's Tanks sample in Unity.](docs/images/card.jpg)

This sample puts a headless dedicated server for Mirror's `Tanks` example on Edgegap. The project already contains the Edgegap Unity plugin, so you build, containerize and upload the server from the Unity Editor.

Full documentation: [Mirror Tanks on Edgegap](https://docs.edgegap.com/docs/sample-projects/mirror-on-edgegap).

For a Mirror sample with a browser (WebGL) client and matchmaking, see [netcode-game-sample-webgl-mirror-tanks](https://github.com/edgegap/netcode-game-sample-webgl-mirror-tanks).

## Requirements

- Unity 2021.3 LTS with the **Linux Build Support** and **Linux Dedicated Server Build Support** modules
- Git (Unity fetches the Edgegap plugin from GitHub)
- Docker Desktop, running
- An [Edgegap](https://app.edgegap.com) account

## Build and deploy the server

1. Open the project in Unity 2021.3 or later. The scene `Assets/Mirror/Examples/Tanks/Scenes/Scene.unity` is the only scene in the build.
2. Open **Tools > Edgegap Server Hosting**, sign in, then use the steps from top to bottom: **Build server** (Linux Dedicated Server, written to `Builds/EdgegapServer`), **Containerize with Docker**, then **Upload image and create app version** (this pushes to the Edgegap registry).
3. Create the application version with one port: **32114**, protocol **UDP** (the KCP transport port set on the `NetworkManager`; if you change it there, use the same value here). The next section does this with the API.
4. Deploy the version. When the deployment is `Ready`, its port mapping shows the external port mapped to 32114.

The server starts by itself (`Auto Start Server Build` is on in the `NetworkManager`), so no start script is needed.

## Set up with the API

One script does the Edgegap side through the [Edgegap API](https://docs.edgegap.com/), no dashboard needed: it creates your registry, logs in with short-lived credentials, pushes the image the plugin built (**Containerize with Docker**), deletes the credentials, then creates the application and a version with one port named `kcp` (`32114`, `UDP`) and **Restart policy: never**. The version name is a UTC timestamp such as `20261217-1530`.

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"     # dashboard: User Settings > Tokens
./scripts/edgegap-setup.ps1 -Image <the image the plugin built> -App mirror-tanks
```

On macOS or Linux (needs `curl` and `jq`): `./scripts/edgegap-setup.sh --image <image> --app mirror-tanks`. The script is idempotent and only reads the token from the environment; it writes nothing to tracked files. Then deploy the version:

```bash
curl -s -X POST https://api.edgegap.com/v1/deploy -H "authorization: $EDGEGAP_API_TOKEN" -H 'content-type: application/json' \
  -d '{"app_name":"mirror-tanks","version_name":"<version>","ip_list":["<your public IP>"]}'
curl -s https://api.edgegap.com/v1/status/<request_id> -H "authorization: $EDGEGAP_API_TOKEN"   # fqdn + ports.kcp.external when Ready
```

<details><summary>The same registry and version calls with curl</summary>

```bash
A="authorization: $EDGEGAP_API_TOKEN"
# 1. registry (idempotent) and short-lived credentials
curl -s -X POST https://api.edgegap.com/v3/container-registry -H "$A"
curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "$A" -H 'content-type: application/json' -d '{"label":"tanks"}'
# -> docker login registry.edgegap.com --username <username> --password-stdin   (password = "secret")
docker tag <image> registry.edgegap.com/<project>/mirror-tanks:20261217-1530
docker push registry.edgegap.com/<project>/mirror-tanks:20261217-1530
curl -s -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "$A"
# 2. application and version
curl -s -X POST https://api.edgegap.com/v1/app -H "$A" -H 'content-type: application/json' -d '{"name":"mirror-tanks","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/mirror-tanks/version -H "$A" -H 'content-type: application/json' -d '{"name":"20261217-1530","is_active":true,"docker_repository":"registry.edgegap.com","docker_image":"<project>/mirror-tanks","docker_tag":"20261217-1530","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,"restart_policy":"never","ports":[{"port":32114,"protocol":"UDP","to_check":true,"tls_upgrade":false,"name":"kcp"}]}'
```

</details>

Prefer clicking? The [Edgegap dashboard](https://app.edgegap.com) offers the same steps.

## Connect a client

1. Open the scene in the Editor and select the `NetworkManager` object.
2. Set **Network Address** to the deployment's FQDN (or public IP) and the Transport **Port** to the external port from **Port Mapping**.
3. Press Play, then **Client** in the Mirror HUD. Your tank spawns on the Edgegap server.

Stop the deployment when you are done (`POST /v1/stop/<request_id>`, or from the dashboard).
