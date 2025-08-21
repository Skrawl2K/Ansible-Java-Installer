# ☕ Java Installer (Windows) — Ansible Playbook

This playbook installs a specific Java version on a target Windows host from a predefined network share. Designed for use in AWX with extra_vars input from dashboards (e.g. Grafana) or POST via Postman.


## 🔧 How It Works

- Pulls JDK installation files from a network location (e.g. `\\network-share\jdk`)
- Installs to a configurable destination (e.g. `C:\Program Files\Java`)
- Sets JAVA_HOME and updates system PATH

No internet access is required — everything is handled via UNC paths and PowerShell.


## 📥 Required Extra Vars (AWX or CLI)

Below is an example block you can provide via your job template `extra_vars`.



  "extra_vars": {
{
  "target_host": "dyn_hosts",
  "target_list": [
    "xyz-app-04a.blarp.local",
    "xyz-app-07c.blarp.local"
  ],
  "java_version": "JDK8.0.462",
  "java_source_base": "\\\\blarp-storage\\ci\\infrastructure\\JAVA",
  "java_target_base": "C:\\java"
}

}




## Note the inventory file is only there so AWX doesn't stall while using extra vars beeing received via POST.

## Unchanging variables are stored in vars/static.yaml like the data for the ansible user.
