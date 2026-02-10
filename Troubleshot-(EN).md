## Recalbox script

### `CRLF` / `LF` run script issue 

If your Recalbox doesn't seem to reach Home Assistant, while you have your script in `userscripts`,
please make sure the `.sh` file is using "LF" line separator :
- You can run via SSH `sh <path-to-the-script>` :  
  if there are errors saying "\r" is invalid, it means
  your sh file line separators have been modified, while it must not.
- Or you can simply open the `.sh` file in a compatible editor, like your IDE, or Notepad++,
  and check on the bottom right corner if it is shown `CRLF` (wrong) or `LF` (good).  

If you downloaded the file with git on windows, the line separator could have been automatically 
changed to CRLF, while Recalbox script only accepts LF.
In that case, type `git config --global core.autocrlf input` in command line, to make sure that 
git keeps the "LF" as it was in the file, without changing it.

Also, make sure that you are using the latest script version.
If your script version is too old, a message will be shown in your Recalbox Card.



## Network

### IP v6

When your Home Assistants resolves the hostname of your Recalbox, it can use IPv6.
It may have some troubles with IP v6, so Recalbox doesn't receive the requests from Home Assistant.
A toast is shown in Home Assistant showing an IPv6 address.

If it happens to you :
- since v1.5.4, a new option allows you to try to force mDNS resolution to IP v4
  ![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/force_ipv4_resolution.png?raw=true)
- if it's not enough, try to disable IP v6 on Home Assistant (Settings, Network, IPv6, disactivate)
- if it's not enough, write the IP address of your Recalbox in the host address of the custom integration

Related HA issues :
- https://github.com/home-assistant/core/issues/161174
- https://github.com/home-assistant/core/issues/161877
