Welcome to the ComfyUI-Linux-Install wiki!

## Troubleshooting:

If the terminal window starts showing fatal errors while bringing up the ComfyUI server, your current installation of ComfyUI is too far removed from the current GitHub version, thus necessitating a rebuild of the basic ComfyUI.

Rename the current ComfyUI directory [ **_mv ~/ComfyUI ~/ComfyUI.old_** ]

Then create a new ComfyUI directory folder in your home directory by running the _comfy.sh_ script. Then copy / merge the following old directories to the new ComfyUI directory:

>   ComfyUI.old/custom_nodes

>   ComfyUI.old/models

>   ComfyUI.old/output

>   ComfyUI.old/web

>   ComfyUI.old/webui.sh

>   ComfyUI.old/extra_model_paths.yaml  << only if your models do not reside in the ComfyUI/models directory. 
>   **Reference:** https://docs.comfy.org/basic-concepts/models

> and any other customized sub-directories within ComfyUI.old


Before you delete any data, do check that the directories and their contents were properly copied to the new ComfyUI directory.

Do a recursive delete of old ComfyUI from your home directory [ rm -rf ~/ComfyUI.old ]

Once you re-start the server, you may get some custom nodes not being loaded. Go to the web interface and use the Manager to update these custom nodes. (Fetch Updates)

