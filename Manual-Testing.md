You can have the emails sent to a specified email address. 

If you use AWS, you will need to provide AWS S3 account details in `config.json`. 

To send emals manually, you will also need to specify details of your SMTP server in `config.json`. 

The email address to send emails to can either by configured in the `package.json` file or added as a parameter like this: 

```bash
npm run mail -- --to="you@example.com"
```