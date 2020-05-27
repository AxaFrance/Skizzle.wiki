# Where can I find the latest version ?
You can download the latest release [here](https://axaguildev.github.io/skizzle/).

# How install dependencies behind a proxy ?
the `npm i` command should do the work but if you are behind a proxy, maybe you should use this command instead : 
`npx cross-env ELECTRON_GET_USE_PROXY=true GLOBAL_AGENT_HTTPS_PROXY=${PROXY_URL} npm i`.

# I can't launch Skizzle on macOS, how to fix it ?
Skizzle is not signed (yet). It can be a problem on some Macs. To fix it, you have to copy the Skizzle app in Application folder being administrator and then type the command : `xattr -rc /Applications/Skizzle.app/`.