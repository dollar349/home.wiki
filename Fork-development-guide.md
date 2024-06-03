For example:
* The component repo is `https://gitlab.com/dev/adc-sensor.git`.   
  I'll use **${ORG_REPO}** for it below
* My fork repo is `https://gitlab.com/dollar/adc-sensor.git`  
  I'll use **${FORK_REPO}** for it below
# Sync original Repo master
```bash
git clone ${FORK_REPO} temp_folder && cd temp_folder 
git add remote up ${ORG_REPO}
git rebase up/master && git push
```