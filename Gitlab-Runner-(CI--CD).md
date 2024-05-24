![image](https://github.com/Yooyoo56/gitlab_CI_CD/assets/76490406/d2ed95d2-e061-4546-a2b9-b9ece5088166)
![image](https://github.com/Yooyoo56/gitlab_CI_CD/assets/76490406/cf34fc54-3847-4ef7-ba02-3bc0439addf8) => Page 163 sur fichier
Install runner executor and linked to the gitlab




Installer runner dans 
	1. Sur local
=> https://docs.gitlab.com/runner/install/linux-repository.html
=> command
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh" | sudo bash

=> sudo dnf install gitlab-runner

verification
Sudo systemctl status gitlab-runner.service



Et puis enregistrer runner with SUDO!!! Sinon il y aura des problemes

Sudo gitlab-runner register  --url https://gitlab.com/  --token glrt-wkkAcR4zj8YghmpY55Rx


	2. Sur docker 
	- Tapper "alpine"  (c'est simple et leger) 
	- On peut le vérifier




Tu as recu un message comme ci-dessous 
Configuration (with the authentication token) was saved in "/etc/gitlab-runner/config.toml" 

Tu vois runners.docker  dans "/etc/gitlab-runner/config.toml"
=> On peut le vérifier avec name or  id




Executor docker pour configurer