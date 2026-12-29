# Start OpenVidu Local Deployment

This GitHub Action sets up an OpenVidu local deployment using Docker Compose for testing and development environments.

## Description

The action performs the following operations:

1. Checks out repository OpenVidu/openvidu-local-deployment
2. Allows using **community/pro** editions
   - If **pro** edition is used, allows using **pion/mediasoup** RTC engines
3. Allows setting up custom tags for each service of the deployment through a JSON object
   - If **pro** edition is used, allows running **openvidu/egress-pro** instead of openvidu/egress, with an OpenVidu PRO license
4. Allows running custom pre-startup commands
5. Starts the OpenVidu services using Docker Compose
6. Waits for the deployment to be ready and accessible
7. Says in the summary of the run which OpenVidu server it is: its image, when it was built and from which commit

## Inputs

| Input Name                       | Description                                                                                                                                                                                                                                                                                                                                                                        | Required | Default Value |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------- |
| `ref-openvidu-local-deployment`  | Branch, tag or commit SHA to checkout in repository OpenVidu/openvidu-local-deployment                                                                                                                                                                                                                                                                                             | No       | `development` |
| `timeout`                        | Maximum time to wait for deployment startup (in milliseconds)                                                                                                                                                                                                                                                                                                                      | No       | `100000`      |
| `openvidu-edition`               | OpenVidu edition to use. Must be one of `community` or `pro`                                                                                                                                                                                                                                                                                                                       | Yes      | `community`   |
| `rtc-engine`                     | RTC engine to use. Only if openvidu-edition == "pro". Must be one of `pion` or `mediasoup`                                                                                                                                                                                                                                                                                         | No       | `mediasoup`   |
| `egress-pro`                     | Run openvidu/egress-pro instead of openvidu/egress, keeping the egress tag. Only if openvidu-edition == "pro". egress-pro exits at startup without a valid license, so `openvidu-pro-license` is required | No | `false` |
| `openvidu-pro-license`           | OpenVidu PRO license egress-pro checks. Pass it from a secret: it is masked in the logs. Only if egress-pro == "true" | No | `""` |
| `openvidu-pro-license-api`       | Licensing API egress-pro checks the license against (e.g. `https://accounts.openvidu.io/dev/` for a development license). Only if egress-pro == "true". If empty, the production one | No | `""` |
| `tags-openvidu-local-deployment` | JSON object with tags for overwriting values in the docker-compose.yaml services of the openvidu-local-deployment. Example: `{"caddy-proxy": "main", "redis": "7.4.2-alpine", "minio": "2025.2.7-debian-12-r0", "mongo": "8.0.4", "dashboard": "main", "ingress": "main", "egress": "v1.9.0", "default-app": "main-demo", "openvidu-v2compatibility": "main", "operator": "main"}` | No       | -             |
| `pre_startup_commands`           | Commands to execute before starting the deployment. The path is the same as the docker-compose.yaml file                                                                                                                                                                                                                                                                           | No       | `""`          |

## Usage

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v6

  - name: Setup OpenVidu Local Deployment
    uses: OpenVidu/actions/start-openvidu-local-deployment@<sha-256> # v<version>
    with:
      ref-openvidu-local-deployment: "main" # Optional: specify a different branch
      timeout: "120000" # Optional: extend timeout to 2 minutes
      openvidu-edition: "pro"
      rtc-engine: "mediasoup"
      tags-openvidu-local-deployment: '{"caddy-proxy": "latest", "redis": "latest", "minio": "latest"}' # Optional: specify custom tags for services
      pre_startup_commands: | # Optional: Add any pre-startup commands here
        echo "Running pre-startup commands..."
        # Custom setup commands here

  - name: Run tests against local OpenVidu
    run: |
      # Your test commands here
      # OpenVidu will be available at http://localhost:7880
```

## Requirements

- Linux GitHub runner with Docker and Docker Compose installed

## Technical Details

- The image of the OpenVidu server has to be in Docker Hub: use the key `openvidu` of `tags-openvidu-local-deployment` to test another tag than `main`, such as `{"openvidu": "test-1234"}`. A tag that starts with `test-` is looked for in the account `openvidudev`, which has the images that are only for tests, and any other in `openvidu`. The action fails if it cannot pull it. The image brings its own mediasoup-worker.
- The images of the other services can also be local ones, built before by the same job.
- With `egress-pro: "true"`, the license goes to the deployment's `.env` file and reaches the egress container as `OPENVIDU_PRO_LICENSE` (and `OPENVIDU_PRO_LICENSE_API`), which egress-pro reads before its config file. If the deployment does not become ready, the action prints the containers and the last lines of the egress log, where a license failure shows.
- Redis keeps its data in memory only (the deployment's own setting writes every change to disk). With a busy disk Redis stops answering for seconds, which made tests fail now and then. So its data is lost when its container restarts.
