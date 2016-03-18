### Setting the debug command line
1. Right click the **Client** project and go to **Properties** > **Configuration Properties** > **Debugging**.
2. In the **Configuration** drop down at the top left choose **All Configurations**.
3. Select the **Command** field, click the drop down arrow, and choose **Browse**...
4. Navigate to **<Steam install location>\steamapps\common\Alien Swarm\** and select **swarm.exe**
5. Select the **Command Arguments** field and enter:
```
-allowdebug -novid -game "<Path to mod>\AlienSwarm\game\mod_swarm"
```

***

### Launching
1. Compile mod in **Release** or **Debug** mode.
2. Press **Local Windows Debugger** or go to **Debug** tab > **Start Debugging**.