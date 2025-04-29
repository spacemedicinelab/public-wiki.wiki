This guide will help you set up the offline PATH (Psychological Assessment Tool for Humans) program, also known as VSS (Virtual Simulation System) or NASA Expedition-APPP, using Docker on your macOS machine.

More information: [Project README](https://github.com/spacemedicinelab/psych-on-ice-php/blob/staging/.docker/documentation/README.md)

# Table of Contents
- [Prerequisites](#Prerequisites)
  - [Visual Studio Code](#Visual-Studio-Code)
  - [Docker Desktop (macOS)](#Docker-Desktop-on-macOS)
- [Install Homebrew (for macOS)](#Install-Homebrew-for-macOS)
- [Install PHP](#Install-PHP)
  - [Troubleshooting: APCu Extension Warning](#Troubleshooting-APCu-Extension-Warning)
- [Setting Up psych-on-ice-php](#Setting-Up-psych-on-ice-php)
  - [Handling phpMyAdmin Errors](#Handling-phpMyAdmin-Errors)
  - [Fixing Web Application Issues](#Fixing-Web-Application-Issues)
- [Installing Dependencies and Starting Docker](#Installing-Dependencies-and-Starting-Docker)
- [Accessing the PATH Program](#Accessing-the-PATH-Program)


# Prerequisites
Before starting, ensure you have the following installed:

## Visual Studio Code
1. Visit the [Visual Studio Code website](https://code.visualstudio.com/).
2. Download and install the version appropriate for macOS.
3. Follow the installation prompts, accepting default settings.

## Docker Desktop on macOS
1. Download Docker Desktop
   - Visit the [Docker Desktop website](https://www.docker.com/products/docker-desktop/).
   - Create a user account on the website.
   - **Download Docker Desktop for macOS**:
     ><img width="560" alt="Docker download page" src="https://github.com/user-attachments/assets/e074f979-36a0-44b8-b498-0d34cf4a5d5d" />

2. **Install Docker Desktop**:
   - Open the downloaded `.dmg` file.
   - Drag the Docker icon to your Applications folder.
   - Double-click Docker in your Applications folder to start it.

3. **Start Docker Desktop**:
   - Wait until the whale icon appears in the menu bar (top of the screen).
   - Open Terminal (press Command (⌘) + Space, type "Terminal", press Enter).
   - Verify installation by typing:
     ```bash
     docker --version
     ```
   - The installation is successful if you see the Docker version number.
   - If you don't see the version information, restart your computer and try again.

# Install Homebrew (for macOS)

📺 Watch the video:

[install Homebrew](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/Homebrew.mp4)

1. Open Terminal (press Command (⌘) + Space, type "Terminal", press Enter).
2. Paste the following command and press Enter:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
3. Follow the on-screen instructions and enter your password when prompted.
   ><img width="560" alt="Homebrew installation" src="https://github.com/user-attachments/assets/c5d3c9a8-a7b2-47a8-b875-1ea81a94829a" />

4. Verify Homebrew installation:
   ```bash
   brew --version
   ```
   ><img width="560" alt="Homebrew version check" src="https://github.com/user-attachments/assets/5583325a-4536-4724-ad1b-53a714b4d3af" />


# Install PHP

📺 Watch the video:

[Install PHP](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/Install_PHP.mp4)

1. Install PHP 7.3
   - In Terminal, run the following commands:
     ```
     brew tap shivammathur/php
     brew install shivammathur/php/php@7.3
     ```
   - Find PHP installation path:
     ```
     brew --prefix php@7.3
     ```
     ><img width="560" alt="PHP installation path" src="https://github.com/user-attachments/assets/a42b21cf-c220-41ff-9889-d876916aa8fb" />

3. Add PHP to PATH:
   - Open your shell configuration file:
     ```
     nano ~/.zshrc
     ```
   - Above the line `# >>> conda initialize >>>`, add PHP's path:
     ```plaintext
     export PATH="/opt/homebrew/opt/php@7.3/bin:$PATH"
     ```
     **Note:** Replace `/opt/homebrew/opt/php@7.3/bin:$PATH` with your PHP installation path
     ><img width="560" alt="Editing zshrc file" src="https://github.com/user-attachments/assets/f6e6259e-563e-4b71-9b37-c7e660937a8c" />

   - Save and exit: Press Control + X, then Y, then Enter.
   - Reload the configuration in terminal:
     ```
     source ~/.zshrc
     ```

4. Verify PHP installation
   - In Terminal, run
     ```
     php -v
     ```
   - You should see PHP version information displayed.
   ><img width="560" alt="PHP version check" src="https://github.com/user-attachments/assets/a9786b8c-063c-488e-a5fc-e0657c7ebdb3" />

<details>
<summary><b>Troubleshooting: APCu Extension Warning</b></summary>

If you see a warning about the APCu extension, it indicates that there may be an issue with loading the apcu.so file.

><img width="560" alt="APCu warning" src="https://github.com/user-attachments/assets/755f36bb-3717-48eb-891b-2ef79656787f" /> 

1. Configure PCRE2 in terminal:
   ```
   brew unlink pcre2  
   brew link pcre2   
   ```

2. Install APCu in terminal:
   ```bash
   CPPFLAGS="-I/opt/homebrew/include" LDFLAGS="-L/opt/homebrew/lib" pecl install apcu
   ```

3. Restart PHP Service in terminal:
   ```
   brew services restart php@7.3
   ```

4. Verify APCu Installation in terminal:
   ```
   php -m | grep apcu
   ```
   ><img width="560" alt="APCu verification" src="https://github.com/user-attachments/assets/a91cd24c-1bf7-4762-90d8-72766db49e69" />

5. If APCu is still not loading:
   - Find the location for your php.ini file by typing the following code in terminal:
     ```
     php --ini
     ```
   - Navigate to the file in Finder:
     ><img width="560" alt="image" src="https://github.com/user-attachments/assets/a7c0247c-ac1a-48da-b8b7-cab840d80920" />

     ><img width="560" alt="Finder navigation" src="https://github.com/user-attachments/assets/0c7e28be-eaab-49a1-b305-9030cdde9c37" />

   - Open the `php.ini` file in a text editor.
   - Add or uncomment the line in the `php.ini` file:
     ```
     extension=apcu.so
     ```
     ><img width="560" alt="php.ini APCu line" src="https://github.com/user-attachments/assets/37ee8fd8-c53b-4dd5-b6b7-073a9e733119" />

   - Save the file and restart PHP:
     ```
     brew services restart php@7.3
     ```

</details>


# Setting Up psych-on-ice-php

📺 Watch the video:

[download and edit psych-on-ice-php production zip](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/download_psych-on-ice-php.mp4)

### Setup the Project
   - Open Visual Studio Code.
   - Click on "File" > "Open Folder".
   - Navigate to and select your project folder.
   - Click "Select Folder" to open the project.

### Configure Environment Variables
1. Create .env file
   - In Visual Studio Code, locate the `.env.example` file.
   - Right-click on it and select "Copy".
   - Right-click in the same directory and select "Paste".
   - Rename the new file to `.env`.
   - **Get your user ID by running the following code interminal:**
     ```
     id
     ```
     **Example output:** `uid=501(username) gid=20(staff) groups=20(staff),...` Your user ID is the number after uid= (501 in this example).
   - **Check if local ports 80 and 3306 are free by running the following code in terminal:**
       ```
       lsof -i tcp:80
       lsof -i tcp:3306
       ```
       ><img width="560" alt="Port check" src="https://github.com/user-attachments/assets/755f36bb-3717-48eb-891b-2ef79656787f" />
       
   - If ports are occupied, open the `.env` file and update these lines:
     ```
     WEB_PORT=80 # (or any free port)
     MYSQL_PORT=3306 # (change if occupied)
     PHPMYADMIN_PORT=8080 # (change if occupied)
     ```
     For example, change `WEB_PORT` to 8080 if the original port 80 is occupied.
     ```
     WEB_PORT=8080
     ```
   - **Press Command + S to save the file.**

2. Copy and modify config file
   - Right-click on your project folder in VS Code.
   - Select "Open in Terminal".
   - Run this command:
     ```
     cp config/env_example.php config/env.php
     ```
   
3. Downgrade Xdebug in dev_Dockerfile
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
   - **Press Command + S to save the file.**

<details>
<summary><b>Handling phpMyAdmin Errors </b></summary>

📺 Watch the video:

[Handling phpMyAdmin Errors](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/Handling_phpMyAdmin_Errors.mp4)

If you encounter errors when accessing phpMyAdmin:

1. Modify the `.env` File
   - Open the `.env` file in Visual Studio Code.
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
   - **Save the file (Command + S).**
   - In Terminal (make sure you're in the project directory), run
     ```
     docker-compose restart phpmyadmin
     ```

2. If errors Persist
   - In Terminal, run these commands:
     ```
     docker stop poi_dev_phpmyadmin
     docker rm poi_dev_phpmyadmin
     ```
   - Then create a new container:
     ```
     docker run -d --name poi_dev_phpmyadmin \
     --network poi_dev_poi_network \
     -e PMA_HOST=db \
     -e PMA_USER=user \
     -e PMA_PASSWORD=pass \
     -p 8080:80 \
     phpmyadmin/phpmyadmin
     ```
</details>

<details>
<summary><b>Fixing Web Application Issues</b></summary>
If you encounter errors related to country lists or reCAPTCHA in the web application:

📺 Watch the video:

[Replace problematic sections](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/Replace_problematic_sections.mp4)

1. Replace the country list retrieval code (around line 180)
   - In Visual Studio Code, open the project folder.
   - Navigate to the "account" folder in your project directory.
   - Open the file "signup.php" (double-click on it in the file explorer panel).
   - Scroll down to locate the country list code (around line 180).
   - Replace this code:
```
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
```bash
<!-- add the countries form group -->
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
   - **Press Command + S to save the file.**

2. Replace the reCAPTCHA code
   - In the same file (account/signup.php) where you replaced the country list code.
   - Scroll down slightly to locate the reCAPTCHA code (around line 190).
   - Replace this code:
```bash
<?php if (!empty($_ENV['reCaptcha_key']) && $_ENV['APP_ENV']!='development' && is_connected() && domain_check()): ?>
    <div class="g-recaptcha form-group" data-sitekey="<?php echo $_ENV['reCaptcha_key']; ?>"></div>
    <script type="text/javascript" src="https://www.google.com/recaptcha/api.js?hl=en"></script>
<?php endif ?>
```
   - With this new code:
```bash
<?php /* reCAPTCHA temporarily disabled for development */ ?>
```
   - Press Command + S to save the file.
   - The signup form should now work without requiring reCAPTCHA verification.

</details>

# Installing Dependencies and Starting Docker

📺 Watch the video:

[Installing Dependencies and Starting Docker](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/Installing_Dependencies_and_Starting_Docker.mp4)

📺 Watch the video:

[Restart the Docker Compose](https://rcweb.dartmouth.edu/Spacelab/Suwen/path_instruction/restart_the_docker_compose.mp4)

1. Navigate to the Project Directory
   - Open Terminal (press Command (⌘) + Space, type "Terminal", press Enter).
   - Type:
   ```
   cd /path/to/your/project/psych-on-ice-php
   ```
   - Replace `/path/to/your/project` with your actual project path.

2. Install Node.js (if needed)
   - Check if Node.js is already installed by running the following code in Terminal:
     ```
     node -v
     npm -v
     ```
   - If not installed, run:
     ```
     brew install node
     ```
   - Verify installation:
     ```
     node -v
     npm -v
     ```

3. Install Project Dependencies
   - In Terminal, ensure you're in the project directory.
   - Run these commands
     ```
     npm install
     composer install
     ```
   - Wait for the installations to complete.

4. Start Docker Containers
   - Ensure Docker Desktop is running (check for the whale icon in the menu bar).
   - In Terminal, ensure you're in the project directory.
   - Run
     ```
     docker-compose up -d
     ```
   - Wait for all containers to start.

5. Check Startup Logs
   - In Terminal, run:
     ```
     docker-compose logs -f
     ```
   - Press Control + C when you want to stop viewing the logs.

6. Wait patiently for 15-30 minutes
   - The first startup can take considerable time as Docker downloads and builds all necessary components.
   - Do not close Terminal or Docker Desktop during this time.

# Accessing the PATH Program
Once all services are running:
1. Open your web browser (Safari, Chrome, Firefox, etc.)
2. Navigate to: http://localhost:8000/account/login.php (or the port you specified in your .env file)
3. You should see the PATH / VSS / NASA Expedition-APPP login screen
4. Log in with your credentials or create a new account

**Security Note: **If you are using a shared computer, please remember to log out after each session to protect your personal information.
