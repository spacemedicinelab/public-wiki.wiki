
This guide will help you set up the offline PATH program, also known as VSS or NASA Expedition-APPP, using Docker on your Windows machine.

# Table of Contents
- [Prerequisites](#Prerequisites)
  - [Visual Studio Code](#Visual-Studio-Code)
  - [Docker Desktop (Windows)](#Docker-Desktop-Windows)
- [Install PHP on Windows](#Install-PHP-on-Windows)
- [Setting Up psych-on-ice-php](#Setting-Up-psych-on-ice-php)
  - [Setup the Project](#Setup-the-Project)
  - [Handling phpMyAdmin Errors](#Handling-phpMyAdmin-Errors)
  - [Fixing Web Application Issues](#Fixing-Web-Application-Issues)
- [Install Dependencies and Start Docker](#Install-Dependencies-and-Start-Docker)
- [Accessing the PATH Program](#Accessing-the-PATH-Program)

# Prerequisites

Before starting, ensure you have the following installed:

## Visual Studio Code
- Visit the [Visual Studio Code website](https://code.visualstudio.com/).
- Download and install the Windows version.
- Follow the installation prompts, accepting default settings.
  >![vsc](https://github.com/user-attachments/assets/829e0f82-f531-4cd1-b42a-3ff0029fa263)

## Docker Desktop (Windows)
1. **Install WSL 2 (required for Docker Desktop)**
   ```
   # Open Command Prompt by pressing Windows key + R, type "cmd", then click "OK"
   wsl --install
   ```
   - Restart your computer after installation.

2. **Install Docker Desktop**
   - Visit the [Docker Desktop website](https://www.docker.com/products/docker-desktop/).
   - Create a user account on the website.
   - Download Docker Desktop for Windows.
     >![docker download](https://github.com/user-attachments/assets/67575e40-a950-4176-a8bf-42b9aa29090a)

   - Ensure your Windows meets requirements (Windows 10 64-bit: Pro, Enterprise, or Education, version 1607+).
   - Run the installer and follow on-screen instructions.

3. **Start Docker Desktop**
   - Look for the Docker Desktop shortcut in your Start menu or desktop and double-click to launch it.
   - Wait until the whale icon appears in the system tray.
   - Open Command Prompt (Windows key + R, type "cmd", click "OK").
   - Verify installation by typing:
     ```
     docker --version
     ```
     >![double check the version of docker](https://github.com/user-attachments/assets/7318e0a8-6615-4892-93da-87cc04c70e90)
   
   - The installation is successful if you see similar results to the screenshot above (showing the Docker version number).
   - If you don't see the version information, restart your computer and try again.

# Install PHP on Windows

📺 Watch the video:

[install PHP](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/install_php.mp4)

1. **Download PHP**
   - Visit the [PHP for Windows website](https://windows.php.net/downloads/releases/archives/).
   - Download **php-7.3.11-win32-vc15-x64.zip** (zip package) for your system architecture (typically x64).
     >![php_package](https://github.com/user-attachments/assets/b4833ebc-3e77-495e-8831-e6ca29eaf3ac)

2. **Extract PHP Files**
   - Open File Explorer (Windows key + E).
   - Navigate to `C:\` drive by clicking on "This PC" in the left panel, then double-clicking on "Local Disk (C:)".
   - Right-click in the empty space in the `C:\` drive window.
   - Select "New" > "Folder" from the context menu.
     ><img width="746" alt="image" src="https://github.com/user-attachments/assets/6c6d7e88-bf64-4557-be23-89b124bcf1e1" />

   - Type php and press Enter to create the directory: `C:\php`.
     >![add_path_to_c](https://github.com/user-attachments/assets/7977ddcf-c9cb-425f-84b0-d8d223f92363)

   - Locate your downloaded PHP zip file (usually in your Downloads folder).
   - Right-click on the zip file and select "Extract All...".
   - In the dialog box that appears, click "Browse" and navigate to the `C:\php` folder you just created.
     >![add_path_to_c_2](https://github.com/user-attachments/assets/14e4391d-6127-4aa9-b9f3-f0d8b40a7379)

   - Click "Extract" to extract all files to this directory.
   - After extraction is complete, open the `C:\php` folder and locate the `php.ini-development` file.
   - Right-click on the `php.ini-development` file.
   - Select "Copy" from the context menu.
   - Right-click in an **empty** area within the same folder (be careful not to right-click on any file).
   - Select "Paste" from the context menu.
   - Right-click on the newly created copy (named "php.ini-development - Copy").
   - Select "Rename".
   - Type `php.ini` and press Enter to rename the file.
     >![add_path_to_c_3](https://github.com/user-attachments/assets/7c98bf36-c4e5-4ef2-82e9-ad6d87df6d3d)

3. **Configure PHP**
   - Right-click on `php.ini` and select "Open with Notepad" or other text editor.
   - Press Ctrl+F to search for each of these extensions.
   - Uncomment the following extensions by removing semicolons (;) from the beginning of each line:
     ```
     extension=curl
     extension=fileinfo
     extension=mbstring
     extension=mysqli
     extension=openssl
     extension=pdo_mysql
     extension=gd2 (or extension=gd)
     ```
     >![modify_php](https://github.com/user-attachments/assets/12137eed-5040-471d-b9ee-beeebfddb975)

   - **Press Ctrl+S to save the file.**
   - Close the text editor.

4. **Add PHP to PATH**
   - Right-click "This PC" or "My Computer" on your desktop or in File Explorer.
   - Select "Properties".
   - Click "Advanced system settings".
   - Click "Environment Variables".
   - Under "System variables", find and select "Path", click "Edit".
   - Click "New" and type `C:\php`.
     >![environment_var](https://github.com/user-attachments/assets/33071210-fe0a-4bd5-8d9a-84c7dc1c2d98)

   - Click "OK" on all open dialogs to save changes.

5. **Verify PHP installation**
   - Open a new Command Prompt window (Windows key + R, type "cmd", click "OK").
   - Type the following command and press Enter:
   ```
   php -v
   ```
     >![installed_php](https://github.com/user-attachments/assets/8da964c0-3f49-45f6-abc3-571922d4ca1e)
   
   - You should see PHP version information displayed.

# Setting Up psych-on-ice-php

📺 Watch the video:

[Setup psych-on-ice-php](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/download_path_package.mp4)

### Setup the Project
- Open Visual Studio Code.
- Click on "File" > "Open Folder".
- Navigate to and select your project folder.
- Click "Select Folder" to open the project.

### Configure Environment Variables
1. **Create .env file**
   - In Visual Studio Code, locate the `.env.example` file.
   - Right-click on it and select "Copy".
   - Right-click in the same directory and select "Paste".
   - Rename the new file to `.env`.
     ><img width="796" alt="image" src="https://github.com/user-attachments/assets/9183b43f-007c-4a95-8d28-f11267915bb6" />

   - Open the Command Prompt (Windows key + R, type "cmd", click "OK").
   - Check if ports 80 and 3306 are free by typing:
     ```
     netstat -ano | findstr :80
     netstat -ano | findstr :3306
     ```
     ><img width="1021" alt="image" src="https://github.com/user-attachments/assets/350fd8c3-c685-4977-a67d-493232ecda1e" />

   - If ports are occupied, open the `.env` file in Visual Studio Code and update:
     ```
     WEB_PORT=8080
     MYSQL_PORT=3306
     PHPMYADMIN_PORT=8080
     ```
   - **Press Ctrl+S to save the file.**

2. **Copy and modify config file**
   - In Visual Studio Code, folder config, locate the `env_example.php` file.
   - Right-click on it and select "Copy".
   - Right-click in the same directory and select "Paste".
   - Rename the new file to `env.php`.
     ><img width="800" alt="image" src="https://github.com/user-attachments/assets/755648b4-57de-45de-9e51-34b169c967c3" />

3. **Downgrade Xdebug in dev_Dockerfile**
   - In Visual Studio Code, navigate to `./.docker/docker-web/dev_Dockerfile`.
   - Locate the xdebug installation section.
   - Replace it with:
     ```
     RUN yes | pecl install xdebug-2.9.8 \
         && echo "zend_extension=$(find /usr/local/lib/php/extensions/ -name xdebug.so)" > /usr/local/etc/php/conf.d/xdebug.ini \
         && docker-php-ext-enable xdebug \
         && echo "xdebug.mode = debug,profile,trace" >> /usr/local/etc/php/conf.d/xdebug.ini \
         && echo "xdebug.start_with_request = yes" >> /usr/local/etc/php/conf.d/xdebug.ini \
         && echo "xdebug.discover_client_host = 0" >> /usr/local/etc/php/conf.d/xdebug.ini \
         && echo "xdebug.client_port = 9003" >> /usr/local/etc/php/conf.d/xdebug.ini \
         && echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/xdebug.ini
     ```
     ><img width="799" alt="image" src="https://github.com/user-attachments/assets/b28f55b4-cd38-430f-9944-f1dbe4ac2983" />

   - **Press Ctrl+S to save the file.**

<details>
<summary><b>Handling phpMyAdmin Errors </b></summary>

📺 Watch the video:

[Handling phpMyAdmin Errors](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/phpadmin_fix.mp4)

1. **Modify the `.env` File**
   - Open the `.env` file in Visual Studio Code
   - Find and change:
     ```
     PMA_USER=root
     PMA_PASSWORD=${MYSQL_ROOT_PASSWORD}
     ```
   - To:
     ```
     PMA_USER=${DB_USERNAME}
     PMA_PASSWORD=${DB_PASSWORD}
     ```
     ><img width="798" alt="image" src="https://github.com/user-attachments/assets/19f1f27f-8f27-4494-b9d6-7377abd2ed7c" />

   - Save the file (Ctrl+S).
   - Right-click on your project folder.
   - Select "Open in Terminal" from the context menu (this will open Command Prompt directly in your project directory).
     ><img width="291" alt="image" src="https://github.com/user-attachments/assets/f98efb78-32e4-4c80-a301-28ce05fcfbff" />

   - Restart container by typing:
     ```
     docker-compose restart phpmyadmin
     ```

2. **If errors persist**
   - Open Command Prompt.
   - Stop and remove the current phpMyAdmin container:
     ```
     docker stop poi_dev_phpmyadmin
     docker rm poi_dev_phpmyadmin
     ```
   - Create a new container with explicit parameters:
     - If using **Command Prompt** (cmd.exe), then type:
       ```bash
       docker run -d --name poi_dev_phpmyadmin ^
       --network poi_dev_poi_network ^
       -e PMA_HOST=db ^
       -e PMA_USER=user ^
       -e PMA_PASSWORD=pass ^
       -p 8080:80 ^
       phpmyadmin/phpmyadmin
       ```
     - If using **PowerShell**, then type:
       ```bash
       docker run -d --name poi_dev_phpmyadmin `
       --network poi_dev_poi_network `
       -e PMA_HOST=db `
       -e PMA_USER=user `
       -e PMA_PASSWORD=pass `
       -p 8080:80 `
       phpmyadmin/phpmyadmin
       ```

</details>

<details>
<summary><b>Fixing Web Application Issues </b></summary>
If you encounter errors related to country lists or reCAPTCHA:

📺 Watch the video:

[Fixing Web Application Issues](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/fix_country_reCAPTCHA.mp4)


1. **Replace country list retrieval code** (around line 180):
   - In Visual Studio Code, open the project folder.
   - Navigate to the "account" folder in your project directory.
   - Open the file "signup.php" (double-click on it in the file explorer panel).
   - Scroll down to locate the country list code (around line 180).
   - Replace this code:
     ```php
     <!-- add the countries form group -->
     <?php
     $site_url = (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on' ? "https" : "http")."://".$_SERVER['HTTP_HOST'];
     $arrContextOptions=array(
         "ssl"=>array(
             "verify_peer"=>false,
             "verify_peer_name"=>false,
         ),
     );
     echo file_get_contents($site_url."/public/countries", false, stream_context_create($arrContextOptions))
     ?>
     ```
   - With this new code:
     ```php
     <!-- add the countries form group -->
     <div class="form-group">
         <select name="country">
             <option value="">Select your country</option>
             <option value="US">United States</option>
             <option value="GB">United Kingdom</option>
             <option value="CA">Canada</option>
             <option value="AU">Australia</option>
             <option value="CN">China</option>
             <option value="JP">Japan</option>
             <option value="IN">India</option>
             <option value="DE">Germany</option>
             <option value="FR">France</option>
             <option value="BR">Brazil</option>
             <option value="RU">Russia</option>
             <option value="KR">South Korea</option>
             <option value="IT">Italy</option>
             <option value="ES">Spain</option>
             <option value="MX">Mexico</option>
             <option value="ID">Indonesia</option>
             <option value="NL">Netherlands</option>
             <option value="SA">Saudi Arabia</option>
             <option value="CH">Switzerland</option>
             <option value="AR">Argentina</option>
             <option value="SE">Sweden</option>
             <option value="PL">Poland</option>
             <option value="BE">Belgium</option>
             <option value="NO">Norway</option>
             <option value="AT">Austria</option>
             <option value="IL">Israel</option>
             <option value="DK">Denmark</option>
             <option value="SG">Singapore</option>
             <option value="ZA">South Africa</option>
         </select>
     </div>
     </div>
     ```
   - **Press Ctrl+S to save the file.**

2. **Replace reCAPTCHA code** (around line 190):
   - In the same file (`account/signup.php`) where you replaced the country list code.
   - Scroll down slightly to locate the reCAPTCHA code (around line 190).
   - Replace this code:
     ```php
     <?php if (!empty($_ENV['reCaptcha_key']) && $_ENV['APP_ENV']!='development' && is_connected() && domain_check()): ?>
         <div class="g-recaptcha form-group" data-sitekey="<?php echo $_ENV['reCaptcha_key']; ?>"></div>
         <script type="text/javascript" src="https://www.google.com/recaptcha/api.js?hl=en"></script>
     <?php endif ?>
     ```
   - With this new code:
     ```php
     <?php /* reCAPTCHA temporarily disabled for development */ ?>
     ```
   - Press Ctrl+S to save the file.
   - The signup form should now work without requiring reCAPTCHA verification.

</details>

# Install Dependencies and Start Docker

📺 Watch the video:

[install Node.js](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/install_node_js.mp4)

📺 Watch the video:

[install APCU and Composer](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/windows/compose.mp4)

1. **Navigate to project directory**
   - Open Command Prompt (Windows key + R, type "cmd", click "OK").
   - Type:
   ```
   cd \path\to\your\project\psych-on-ice-php
   ```
   - Replace '\path\to\your\project' with your actual project path.

2. **Install Node.js (if needed)**
   - Open your web browser.
   - Visit [nodejs.org](https://nodejs.org/en).
   - Download the recommended LTS version for Windows.
   - Double-click the downloaded `.msi` file to start the installation.
   - Check the box that says "Automatically install the necessary tools" during installation.
   - Complete the installation wizard by clicking "Next" through the prompts.
   - **Make sure to select the option to add Node.js to your PATH during installation.**
     ><img width="424" alt="image" src="https://github.com/user-attachments/assets/d0f37476-01c0-4e13-9bfc-fb8ad9ab1569" />

   - Click "Install" and wait for the installation to complete.
   - Restart your computer after installation is complete.
   - Open a new Command Prompt window.
   - Verify installation by typing:
     ```
     node -v
     npm -v
     ```
     >![check_node_npm](https://github.com/user-attachments/assets/090051e4-ef0f-486f-930a-07988446f4a9)

3. **Install project dependencies**
   - In Command Prompt, ensure you're in the project directory.
   - Type:
     ```
     npm install
     ```
     ><img width="1020" alt="image" src="https://github.com/user-attachments/assets/ed4df36f-0705-44ca-9652-0e53d4db83f3" />

   - Wait for the installation to complete.

4. **Install APCu extension**

   - Open your web browser.
   - Visit [PECL Windows downloads](https://windows.php.net/downloads/pecl/releases/apcu/).
   - Find version compatible with PHP 7.3 and your system architecture. For example, `php_apcu-5.1.18-7.3-ts-vc15-x64.zip`.
   - Download the appropriate version.
   - Extract the ZIP file.
   - Copy the files in the above folder to `C:\php\ext` directory.
     >![php_apcu_dll](https://github.com/user-attachments/assets/22516614-74bd-4290-80cc-531efdce1127)

   - Open `C:\php\php.ini` in Notepad or another text editor.
   - Add the following line:
     ```
     extension=php_apcu.dll
     ```
     >![extension_gd2](https://github.com/user-attachments/assets/42506573-a2a9-4d72-b00e-47c6dcf84cc7)

   - Save the file.
   - Open a new Command Prompt window.
   - Verify installation by typing:
     ```
     php -m | findstr apcu
     ```
     >![apcu](https://github.com/user-attachments/assets/b94b2d60-5860-41d4-9471-5e8263fe41de)

5. **Install Composer and dependencies**
   - In Command Prompt, ensure you're in the project directory.
   - Copy and paste each of these commands one by one, pressing Enter after each:
     ```
     php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
     php composer-setup.php
     php -r "unlink('composer-setup.php');"
     php composer.phar install
     ```
     ><img width="912" alt="image" src="https://github.com/user-attachments/assets/986bff71-6846-4bfb-ab7a-ed1a4f5586b4" />

   - Wait for each command to complete before running the next one.

6. **Start Docker containers**
   - Ensure Docker Desktop is running (check for the whale icon in your system tray)
   - In Command Prompt, ensure you're in the project directory.
   - Type:
     ```
     docker-compose up -d
     ```
     ><img width="911" alt="image" src="https://github.com/user-attachments/assets/7624be6c-bbf1-496d-a418-ec0dfb041362" />

   - Wait for all containers to start.

7. **Check startup logs**
   - In Command Prompt, type:
   ```
   docker-compose logs -f
   ```
   - Press Ctrl+C when you want to stop viewing the logs.

8. **Wait patiently for 15-30 minutes**
   - The first startup can take considerable time as Docker downloads and builds all necessary components.
   - Do not close Command Prompt or Docker Desktop during this time.


# Accessing the PATH Program

Once all services are running:
1. Open your web browser (Chrome, Firefox, Edge, etc.)
2. Navigate to: http://localhost:8000/account/login.php
3. You should see the PATH / VSS / NASA Expedition-APPP login screen
4. Log in with your credentials or create a new account
><img width="1318" alt="image" src="https://github.com/user-attachments/assets/0f9985b9-e048-4cea-9022-cd60b45e7bb6" />

**Security Note:** If you are using a shared computer, please remember to log out after each session to protect your personal information.


