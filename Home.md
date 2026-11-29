Welcome to the ComfyUI-Linux-Install wiki!

## Troubleshooting:

If the terminal windows starts showing errors while bringing up ComfyUI, create a new directory folder in your home directory. Then copy or move the following old directories to the new ComfyUI directory:

>   ComfyUI/custom_nodes

>   ComfyUI/models

>   ComfyUI/output

>   ComfyUI/web

>   ComfyUI/webui.sh

> and any other customized sub-directories within ComfyUI


Do a recursive delete of ComfyUI from your home directory [ rm -rf ~/ComfyUI ]

Run the saved webui.sh script so that ComfyUI is re-installed. Do a Control-C to stop the server.

Then copy over the saved directories to the new ComfyUI. If you use the GUI file manager program (Nemo on some Linux distributions), tell it to merge the saved directories into the new ComfyUI directory.

Before you delete the saved directories, do check that they were properly copied to the new ComfyUI directory.

Once you re-start the server, you may get some custom nodes not being loaded. Go to the web interface and use the Manager to update these custom nodes. (Fetch Updates)

