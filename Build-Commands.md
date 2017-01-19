## Build Commands

`npm start` Start the build process. A new browser tab will open with a server pointing to your project files.

`npm run build` to inline CSS into HTML along with the rest of the build process.

`npm run litmus` to build as above, then submit to litmus for testing. *AWS S3 Account details required (config.json)*

`npm run mail` to build as above, then send to specified email address for testing. *SMTP server details required (config.json)*

`npm run zip` to build as above, then zip HTML and images for easy deployment to email marketing services.