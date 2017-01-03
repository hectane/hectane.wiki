### General Questions

**Does Hectane receive emails?**  
No, Hectane is an email _client_. It communicates with SMTP servers to facilitate the delivery of emails.

**Can Hectane be used as an SMTP relay?**  
No, Hectane currently accepts mail for delivery _only_ through its HTTP API. However, if you are writing an application in Go, you can [use the mail queue directly](Hectane Package). (Support for SMTP is currently in `master` awaiting the next release.)

**Do I still need Postfix?**  
No, Hectane assumes the role of Postfix when it comes to sending email.

**Isn't sending email correctly very difficult?**  
Yes. Hectane was carefully designed to follow [RFC 5321](https://tools.ietf.org/html/rfc5321) wherever reasonably possible. This includes looking up MX records, delivering to hosts according to priority, A record fallback, and delivery retry. (A slightly different algorithm is used for delivery retry than the one recommended in the RFC.)

**Why does Hectane need a storage directory?**  
Because SMTP does not guarantee immediate delivery. If the Hectane daemon were shut down before a message was able to be delivered, the message would be lost forever. The storage directory persists the messages until they can be delivered or a predetermined number of attempts have failed.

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

**Do you have installers for Windows?**  
Yes, please check the [releases page](https://github.com/hectane/hectane/releases). Both x86 and x86_64 binaries are included in the installer.

**Does Hectane run on OS X?**  
Yes, it most likely does. However, this configuration is neither tested nor officially supported. This may change in the future, depending on interest.

**Do you have package for [insert Linux distro]?**  
Maybe. We provide a [PPA for Hectane](https://launchpad.net/~hectane/+archive/ubuntu/hectane), allowing Ubuntu users to install the package using:

    sudo apt-add-repository -y ppa:hectane/hectane
    sudo apt-get update
    sudo apt-get install -y hectane

For other distros, please consult your packaging system.

**How do I secure the HTTP API?**  
Use the `-tls-cert` and `-tls-key` options in conjunction with `-username` and `-password` to provide HTTP basic authentication over TLS.

**Is it safe to specify `-password` on the command-line?**  
Not likely. Instead, use the `-config` option to specify a filename and use that file to store the password:

    {"api": {"password": "12345678"}}

**What does the configuration file look like?**  
The file is in JSON format and is split into three sections:

    {
        "api": {},
        "log": {},
        "queue": {}
    }

The `Config` type in each [package](https://godoc.org/github.com/hectane/hectane) lists the accepted values.