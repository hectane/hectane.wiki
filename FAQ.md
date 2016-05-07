### General Questions

**Does Hectane receive emails?**  
No, Hectane is an SMTP _client_. It communicates with SMTP servers to facilitate the deliver of emails.

**Can Hectane be used as an SMTP client?**  
No, Hectane currently accepts mail for delivery _only_ through its HTTP API. However, if you are writing an application in Go, you can [use the mail queue directly](Hectane Package).

**Do you have installers for Windows?**  
Yes, please check the [releases page](https://github.com/hectane/hectane/releases). Both x86 and x86_64 binaries are included in the installer.

### Hectane Package

**How do I include an attachment?**  
When creating the `email.Email` instance, fill in the `Attachments` variable:

    e := &email.Email{
        //...
        Attachments: []Attachment{
            Filename:    "text.txt",
            ContentType: "text/plain",
            Content:     "This is an attachment",
        }
    }

**How do I attach a binary file?**  
Binary files must be base64-encoded before being attached:

    f, _ := os.Open("image.jpg")
    b, _ := ioutil.ReadAll(f)
    
    e := &email.Email{
        //...
        Attachments: []Attachment{
            Filename:    "image.jpg",
            ContentType: "image/jpg",
            Content:     base64.StdEncoding.EncodeToString(b),
            Encoded:     true,
        }
    }

### Hectane Daemon

**Does Hectane run on OS X?**  
Yes, it most likely does. However, this configuration is neither tested nor officially supported. This may change in the future, depending on interest.