Logs could be very helpful to troubleshoot issues. There are two ways of collecting logs:

## The `Console` application

The `Console` application makes it easy to inspect logs. However, it does not provide a good way for exporting the logs to a file. It's most suitable for ad hoc debugging. Here are the steps:

* Start the built-in `Console` application
* Enter "Visual Minipro" in the search box and select "Process" as type to filter out unrelated messages

<img width="1359" height="1246" alt="image" src="https://github.com/user-attachments/assets/8462a94c-5f23-4eea-8301-b66fbaf012a1" />

## The command line `log` command

The command ling `log` command makes exporting logs to a file easy. Its output can also be used as the input of standard Unix tools for further processing.

* Run the following command from the command line

```
log stream -process "Visual Minipro
```