### Set the thing up

####  Get the emsdk repo
`git clone https://github.com/juj/emsdk.git`

####  Enter that directory
`cd emsdk`

####  Fetch the latest registry of available tools.
`./emsdk update`

####  Download and install the latest SDK tools.
`./emsdk install latest`

(This step will take some time)

[common error ‘broken pipe’: copy  errored files to zips  for broken pine and run install command again]

####  Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
`./emsdk activate latest`

####  Activate PATH and other environment variables in the current terminal
`source ./emsdk_env.sh
Check ex:1`

If things goes well, the below command will work.

`emcc -v`
