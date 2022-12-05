# Welcome to the Hera wiki!

Hera it's cross-platform server management system.

## How it works

1. Selected webhook on hera
1. Added and execute template
1. Get result executing command
1. Profit

## How to use Hera

1. Installing Hera or use [Hera](https://hera-system.oldtyt.xyz) (`User`: `admin`, `password`: `password`)
1. Installing webhook on your server and configure `config.json`
1. [Added template](https://hera-system.oldtyt.xyz/addTemplate) in Hera 
1. If email(`username`) `!=` `admin`, you needed [confirm](https://hera-system.oldtyt.xyz/confirmTemplate) this template from other profile
1. On [this page](https://hera-system.oldtyt.xyz/webhooks) select your webhook and click `RUN`
1. Enter `Time execute command in seconds` and `Template ID`
1. You can get the result of the template execution on [this page](https://hera-system.oldtyt.xyz/commands)
1. Profit

### What is a template

A template is a set of the following parameters:
* `Command`
* `Shebang`
* `Interpreter`
* and etc for executing code Hera

### How the code is executed
1. Webhook gets a task to execute a command with certain parameters
1. Webhook creates a temporary file with the following content:
```
Shebang
Command
```
1. Then runs this file as follows:
`Interpreter temp_file`
1. After execution returns the result to Hera

### Example template for linux
* `Interpreter` - `/bin/sh`
* `Shebang` - `#!/bin/sh`
* `Command` - `ls -la /*`