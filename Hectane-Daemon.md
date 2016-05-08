Hectane is also provided as a daemon designed to run on Windows and POSIX systems.

### Usage

To launch the application, simply run the executable:

    ./hectane [OPTIONS] [COMMAND]

The application recognizes the following commands (Windows only):

- `install` - install the application as a Windows service
- `start` - start the Hectane service
- `stop` - stop the Hectane service
- `remove` - remove the Hectane service

The application recognizes the following options (all of which are optional):

- `-bind` - address to bind to (in the format `host:port` - default is `:8025`)
- `-config` - JSON file containing configuration
- `-cors-origin` - origin to use for CORS headers
- `-debug` - show debug log messages
- `-directory` - storage location for emails awaiting delivery
- `-disable-ssl-verification` - disables verification of server SSL certificates
- `-logfile` - file to write log output to
- `-password` - password for HTTP basic auth
- `-tls-cert` - path to TLS certificate
- `-tls-key` - path to TLS key
- `-username` - username for HTTP basic auth

### API

Once running, Hectane provides an HTTP API that can be used to send emails:

- **POST /v1/raw**
    - Parameters
        - `from` - sender email address
        - `to` - list of recipient email addresses
        - `body` - UTF-8 encoded message body
    - Response
        - The response is either an empty JSON object (indicating success) or a JSON object with an `error` key describing the problem.

- **POST /v1/send**
    - Parameters
        - `from` - sender email address
        - `to` - list of recipient email addresses
        - `cc` - list of carbon copy recipients
        - `bcc` - list of blind carbon copy recipients
        - `subject` - email subject
        - `headers` - a map of additional headers to include
        - `text` - body of the email as plain text
        - `html` - body of the email as HTML
        - `attachments` - a list of attachments:
            - `filename` - filename of the attachment
            - `content_type` - MIME type of the attachment (for example, `text/plain`)
            - `content` - UTF-8 or base64 encoded content of the attachment
            - `encoded` - `true` if `content` is base64 encoded
    - Response
        - The response is either an empty JSON object (indicating success) or a JSON object with an `error` key describing the problem.

- **GET /v1/status**
    - Sample response

            {
                "uptime": 1615,
                "hosts": {
                    "example.com": {
                        "active": false,
                        "length": 2
                    }
                }
            }

- **GET /v1/version**
    - Sample response

            {
                "version": "x.y.z"
            }