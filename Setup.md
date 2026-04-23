# Quick Setup

Download `macOS.zip` from the [release page](https://github.com/franco-rey/Client-MacOS-Support/releases/tag/0.1.1) or [here directly](https://github.com/franco-rey/Client-MacOS-Support/releases/download/0.1.1/MacOS.zip). 

After downloading the application, you may find yourself with an error like these:

<img width="267" height="312" alt="image" src="https://github.com/user-attachments/assets/e791e920-d2b0-43a2-82fd-cdb315ea146b" />

<img width="268" height="276" alt="image" src="https://github.com/user-attachments/assets/9ef6aec4-a76b-4ecb-9567-cd04211cd3d5" />

---

You can find the official support page to fix this [here](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac). If that's not working, you can try these steps too:

1. Navigate to where Rhythia is downloaded. Right click on Rhythia, hold **Option**, then click "*Copy "Rhythia" as Pathname*"

<img width="400" height="273" alt="image" src="https://github.com/user-attachments/assets/b218a2a9-0dca-482b-95dc-63a4407ca106" />

2. Open your Terminal

It'll look something like this:

<img width="561" height="208" alt="image" src="https://github.com/user-attachments/assets/32b290fa-b916-4a45-9953-c18e921328b0" />

3. Enter this into the terminal:

  ```sh
  xattr -cr /[Path_To_Game]/Rhythia.app
  ```

Type in that first half `xattr -cr`, and then paste the path you copied from step 1. For me, that looks like this:

<img width="602" height="142" alt="image" src="https://github.com/user-attachments/assets/9b63d57a-f4d5-4e0c-93ac-ea0f45c57037" />

Works from there! Feel free to add any [issues](https://github.com/franco-rey/Client-MacOS-Support/issues).

---

*This is all kind of scary. Is it safe?*

By default, Apple gatekeeps internet downloaded applications for security reasons. In order to have an app authorized, you generally need the paid Apple Developer Program membership, ~$99/year. The membership provides you with a Developer certificate that you can officially authorize your work with. This is a free and open-source project, so I do not have this membership. The warnings do look scary on purpose, and usage is ultimately built upon trust between you and me. 