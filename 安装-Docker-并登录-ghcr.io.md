1. [Install Docker using the convenience script](https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script)

    ```bash
    curl -fsSL https://get.docker.com -o get-docker.sh
    sudo sh get-docker.sh
    ```

2. [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)

    ```bash
    sudo usermod -aG docker $USER
    newgrp docker 
    ```

3. [Configure Docker to start on boot](https://docs.docker.com/engine/install/linux-postinstall/#configure-docker-to-start-on-boot)

    ```bash
    sudo systemctl enable docker.service

    sudo systemctl enable containerd.service
    ```

4. 登录 Github Container registry

    ```shell
    docker login ghcr.io
    ```
    - Username 为 Github 用户名
    - Password 为具有 `read:packages` 权限的 [PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)