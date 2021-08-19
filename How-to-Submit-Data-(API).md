# Submitting through the API
Data can be submitted through scripted methods to the API.  

## API Documentation 
You can explore the data submission API through the [Swagger API Docs](https://muse.virusseq-dataportal.ca/swagger-ui/#/Muse/Submit).  

## Getting an Access token to submit data
In order to submit data to the API, you must have a token encoding access.  To retrieve your personal token: 
1. Login to the [Virus-Seq portal](https://portal.dev.cancogen.cancercollaboratory.org/login) and click the `Profile and Token` page from the top right user navigation bar. 
2. Click the `Copy` button next to your personal token. 

>**!!  NOTE  !!**
>- Your access token is associated with your user credentials and should **NEVER be shared with anyone**.
>- Your access token lasts only for **24 hours**.

![profile](https://github.com/cancogen-virus-seq/docs/blob/main/profile_and_token_page.png)
### Examples of API usage 
After [preparing your data files](https://github.com/cancogen-virus-seq/docs/wiki/How-to-Submit-Data-(UI)#formatting-your-files), you can use the API and your personal token to format submission requests. 

For example, using **curl:**
```curl
curl --location --request POST 'https://muse.virusseq-dataportal.ca/submissions' \
--header 'Authorization: Bearer <token goes here>' \
--form 'files=@"/path/to/fasta/file-or-files/L00212401.fasta"' \
--form 'files=@"/path/to/metadata/file/metadata.tsv"'
```

### Notes about API Submission
- If your token is expired, your submission will not work. 
- Only one TSV can be uploaded.  One or more `.fasta`, `.fa`, or `.gz` file(s) can be uploaded. 