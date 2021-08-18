# Submitting through the UI
## Formatting your files
Virus metadata is submitted as a `.tsv` file. Viral genome data must be submitted as a `.fasta` file. Up to 5000 samples can be submitted in a single submission, but note that the larger the file the longer the submission will take. FASTA files are accepted individually, or as a single concatenated FASTA containing all samples in one file.

### To format your viral sequence metadata:
1. Download the [metadata TSV Template](https://github.com/cancogen-virus-seq/metadata-schemas/blob/main/virusseq_metadata_template.tsv) for the viral sequence metadata and populate it with accepted values for each field. A reference of the accepted values can be found in this resource.
2. [DataHarmonizer](https://github.com/Public-Health-Bioinformatics/DataHarmonizer) is a tool that can be used to help validate the accepted values for each field in your metadata TSV locally before submitting. Download the tool and follow the instructions on the Github repository to validate metadata before submission.
3. If you are using Excel or Google sheets, make sure all characters are UTF-8 encoded.

### To format your viral sequence files:
1. Make sure they have the file extension `.fasta`, `.fa`, or zipped fastas in `.gz` format.
2. Each sequence must be preceded be a description line, beginning with a `>` character. The description line should include `>hCoV-19/country/identifier/year sequenced`. This identifier must match exactly the "fasta_header_name" column in the metadata TSV file.

## Submitting through the Portal
1. Login to the portal with same email address with which you registered. 
2. Navigate to the `Submission Dashboard` tab in the top left of your screen.  
   - On this page you will see 2 sections: on the left, a list of all past/ongoing submissions, and submission instructions on the right.
3. Format your files according to the specifications above, and then click the `Upload Files` button to select your files. 
4. If submitted metadata and fasta files line up accordingly, you submission will automatically begin. If your submission has data format errors, they will be shown on the screen.  Please correct the files and try the upload again.  

Once submission has been validated, upload will begin immediately.  You will see data reflected in real-time as it published in the Virus-Seq portal.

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
After [preparing your data files](https://github.com/cancogen-virus-seq/docs/wiki/How-to-Submit-Data#formatting-your-files), you can use the API and your personal token to format submission requests. 

For example, using **curl:**
```curl
curl --location --request POST 'https://muse.virusseq-dataportal.ca/submissions' \
--header 'Authorization: Bearer <token goes here>' \
--form 'files=@"/path/to/fasta/file-or-files/L00212401.fasta"' \
--form 'files=@"/path/to/metadata/file/metadata.tsv"'
```

### Notes about API Submission- 
- If your token is expired, your submission will not work. 
- Only one TSV can be uploaded.  One or more `.fasta` or `.fa` file can be uploaded. 
