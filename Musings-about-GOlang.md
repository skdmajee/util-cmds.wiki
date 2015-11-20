So I decided to Go! or rather start the journey.

My first project got me into the following,
  * Find a dockerclient pkg. I settled on [this one](https://github.com/samalba/dockerclient)
  * Found out that I needed to add few more Methods to the existing package. So how do I build package etc. all started.

First get the package
```
   go get github.com/samalba/dockerclient
```
This installs both the library in this case dockerclient.a in pkg/ and all the src in src/ directory. 
Once I figure out the code to add this is what got me stumped. The exported method must start with UPPERCASE letter
```
   func (client *DockerClient) DothisForMe( )()  // this is exported and available from my main routine

   func (client *DockerClient) DothisForMe( )()  // this is not exported
```

Well this was easy. I move on. Now I needed to use a struct that was defined in the pkg and starts with uppercase, so I did following,
```
  this_event := Event{}
```
Nope. It says undefined variable. Why??? Now do the following,
```
  this_event := dockercleint.Event{} // Works now. This type is exported by the pkg dockerclient ONLY
```
Now it starts working. So time to build. For newbies it is best to use the go install cmd with the following option so one can see what is happening.
```
go install -x github.com/samalba/dockerclient
WORK=/tmp/go-build239413827
mkdir -p $WORK/github.com/samalba/dockerclient/_obj/
mkdir -p $WORK/github.com/samalba/
cd /public/sdm/gocode/src/github.com/samalba/dockerclient
/usr/local/go/pkg/tool/linux_amd64/compile -o $WORK/github.com/samalba/dockerclient.a -trimpath $WORK -p github.com/samalba/dockerclient -complete -buildid ed6533fd3b769d2155dc8dcc76d99e914038f369 -D _/public/sdm/gocode/src/github.com/samalba/dockerclient -I $WORK -I /public/sdm/gocode/pkg/linux_amd64 -pack ./auth.go ./dockerclient.go ./example_responses.go ./interface.go ./types.go ./utils.go
mkdir -p /public/sdm/gocode/pkg/linux_amd64/github.com/samalba/
cp $WORK/github.com/samalba/dockerclient.a /public/sdm/gocode/pkg/linux_amd64/github.com/samalba/dockerclient.a
```

It shows the temp workspacem, and where the file is being copied etc. To force build use go install -a
  