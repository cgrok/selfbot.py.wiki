## Hosting on PC
#### Does your terminal say `IMPROPER TOKEN PASSED`?
You entered an incorrect token. Go to your `config.json` file in the `data` folder and re-enter and fix up your token.

#### Does your terminal say something about `SSH CERTIFICATE`?
This error only occurs for people on macs that run python 3.6. To fix it navigate to your `Applications/Python 3.6/` folder and double click the `Install Certificates.command`

## Heroku
#### Does your terminal say `Expecting property name enclosed in double quotes`?
Do not use `config.json`
Ensure your token in the Config Variables is not in quotes  
This is incorrect: `"mfa.xIGsMqTqrn_3YqBGjZfs-EWUUbj924_SlCba3FCLt_I2Jxnv4VkmYs7D-aIe8u877h8uy7egff"`    
It should be:  `mfa.xIGsMqTqrn_3YqBGjZfs-EWUUbj924_SlCba3FCLt_I2Jxnv4VkmYs7D-aIe8u877h8uy7egff`