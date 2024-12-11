The distribution process with Jamf Pro can be planned as follows. However, it is important to note that the .saver files created with the Mac Saver Builder application are unsigned. This may be detected by Apple's Gatekeeper security system as untrusted content. If you do not have a personal or enterprise developer signature, additional steps may be required during the distribution process.

**Note:** This distribution model can be applied similarly with other MDM solutions. You can customize the steps based on your corporate requirements.


## **Packaging with Composer.app**

To distribute a .saver file to managed Macs, you can use Composer to create a .pkg package:

*   **Place the Saver File in the Correct Directory**  
    Copy the .saver file to the `/Library/Screen Savers/` directory.

*   **Drag and Drop into Composer’s SOURCES Area**  
    Drag the .saver file that you copied into the SOURCES area in the Composer application.

*   **Check the Directory Structure**  
    Verify the directory structure in the right panel and ensure the Screen Savers folder is correctly selected.

*   **Set File Permissions**  
    Click the settings icon at the bottom right and select the "Apply Owner and Group to Contents and All Enclosed Items" option. Alternatively, you can run the following commands:

```xml
sudo chown -R root:wheel /Library/Screen\ Savers/MyScreenSaver.saver
```

```xml
sudo chmod -R 755 /Library/Screen\ Savers/MyScreenSaver.saver
```

*   **Create the PKG Package**  
    Click "Build as PKG" to create your .pkg package.

**Note**: If you want to distribute the package during Prestage Enrollment, you need to sign the .pkg file created by Composer with your Jamf Pro CA.


## **Uploading the Package to Jamf Pro**

*   **Log in to Jamf Pro Admin Panel**  
    Go to **Settings > Computer Management > Packages**.

*   **Upload the Package**  
    Click the **New** button and upload the .pkg file you created by dragging and dropping it or selecting it manually.

*   **Prepare for Distribution via Policies**  
    After uploading, click **Save**. The package is now ready for distribution via Policies.


## **Distribute the Package via Policies**

*   **Create a New Policy**  
    In Jamf Pro, go to **Computer > Policies** and create a new policy.
    *   **Trigger**: Recurring Check-in
    *   **Frequency**: Once per Computer

*   **Select the Package**  
    Go to the **Packages** section of the policy you created and select the .pkg file you uploaded.

*   **(Optional) Remove Quarantine**  
    To prevent the screensaver from being quarantined by Gatekeeper, add one of the following commands in the **Files and Processes > Execute Command** section:

```xml
xattr -r -d com.apple.quarantine /Library/Screen\ Savers/MyScreenSaver.saver
```

If the screensaver's name contains spaces:
```xml  
xattr -r -d com.apple.quarantine /Library/Screen\ Savers/My\ Screen\ Saver.saver
```

*   **Distribute the Policy**  
    Define the target computer groups using the **Scope** option and distribute the policy.


## **Configuration Profiles for Setup**

To set the distributed .saver file as the default screensaver, you can create a Configuration Profile:

*   **Create a New Configuration Profile**  
    Go to **Computer > Configuration Profiles** in Jamf Pro and create a new profile.

*   **Select Application & Custom Settings Section**  
    In the **Preference Domain** section, type `com.apple.screensaver`.

*   **Define the Required Keys**  
    Use the following plist example to configure the settings:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>askForPassword</key>
    <true/>
    <key>askForPasswordDelay</key>
    <integer>0</integer>
    <key>idleTime</key>
    <integer>300</integer>
    <key>loginWindowIdleTime</key>
    <integer>300</integer>
    <key>loginWindowModulePath</key>
    <string>/Library/Screen Savers/MyScreenSaver.saver</string>
    <key>moduleName</key>
    <string>MyScreenSaver</string>
  </dict>
</plist>
```


*   **Deploy the Profile**  
    Define the target groups using the **Scope** option and deploy the profile.



