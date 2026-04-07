# Welcome to the OpenModuli Wiki!

   ____                   __  ___          __      ___ <br/>
  / __ \____  ___  ____  /  |/  /___  ____/ /_  __/ (_)<br/>
 / / / / __ \/ _ \/ __ \/ /|_/ / __ \/ __  / / / / / / <br/>
/ /_/ / /_/ /  __/ / / / /  / / /_/ / /_/ / /_/ / / /  <br/>
\____/ .___/\___/_/ /_/_/  /_/\____/\__,_/\__,_/_/_/   <br/>
    /_/ <br/>

![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

OpenModuli is a web application built with Python and Flask that allows you to create, distribute, and archive forms entirely on your own infrastructure—eliminating any dependency on third-party cloud services. it is designed to be self-hosted on your own server or local machine; there is no publicly hosted instance, ensuring full control over your data.

Forms are defined using a custom XML format called `.fxml` (Form XML). Once a form is uploaded, the application serves it to end users and automatically generates a PDF upon submission.

## Target Audience
OpenModuli is designed for parishes, or small organizations looking for a free and straightforward system to manage subscription forms, polls, and surveys.

## Key Features
- `.fxml` Format: Human-readable XML used to define fields, validation rules, and layouts. A built-in Web Editor is included for ease of use.
- PDF Generation: Automatically creates documents from form submissions.
- Total privacy by design: Unlike Big Tech Solutions, we do not monetize, sell, or disclose your data to external services. The project is fully independent, runs on Python 3, and is completely subscription-free.
- Script Support: Forms can integrate a Python script that executes automatically upon submission. The script has full access to the form's data for processing or integration.

## License

OpenModuli is released under the GNU Affero General Public License v3.0 (AGPL v3). Any modified version—including instances made accessible over a network—must have its modified source code released under the same license.