Setup git server

https://www.digitalocean.com/community/tutorials/how-to-use-gitolite-to-control-access-to-a-git-server-on-an-ubuntu-12-04-vps


Install Docker
https://docs.docker.com/engine/installation/ubuntulinux/


Change Docker subnet

1. Stop the Resource Manager services running on the host (for example the entire Resource Manager application if this procedure is being completed on a master server).
2. Shut down serviced and Docker on the host by typing the following on the host command line:
$ systemctl stop serviced
$ systemctl stop docker
3. Remove the existing MASQUERADE rules from the POSTROUTING chain iniptables:
iptables -t nat -F POSTROUTING
4. Remove the existing IP address from the Docker bridge device:
$ ip link set dev docker0 down
$ ip addr del 172.17.42.1/16 dev docker0
5. Pick a subnet you won't need to route to/from your collector. The /24 should be appropriate, unless you require more than 255 containers on a given host. The following example uses 192.168.5.0/24:
$ ip addr add 192.168.5.1/24 dev docker0
$ ip link set dev docker0 up
6. Verify that the interface has the correct IP set:
$ ip addr show docker0
You should see a result similar to the following (the 'state DOWN' is expected at this stage):
docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN
link/ether 56:84:7a:fe:97:99 brd ff:ff:ff:ff:ff:ff
inet 192.168.5.1/24 scope global docker0
valid_lft forever preferred_lft forever
7. Start Docker:
$ systemctl start docker 
8. Verify that the MASQUERADE rule for your new subnet has been added to the POSTROUTING chain:
$ iptables -t nat -L -n
As part of the response, you should expect to see the following for your Docker subnet:
Chain POSTROUTING (policy ACCEPT)
target prot opt source destination
MASQUERADE all -- 192.168.9.0/24 0.0.0.0/0
9. If you see those expected results, start serviced:
$ sytemctl start serviced

Configure docker
/etc/default/docker

DOCKER_OPTS="--insecure-registry=https://index.docker.io -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock"

Install Jenkins
https://github.com/jenkinsci/docker

docker run --name jenkins -d -p 8080:8080 -p 50000:50000 -v /home/viltrain/jenkins:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock -v $(which docker):/usr/bin/docker -v /usr/lib/x86_64-linux-gnu/libapparmor.so.1.1.0:/lib/x86_64-linux-gnu/libapparmor.so.1 jenkins


Instal jenkins DSL en Git plugins
https://github.com/jenkinsci/job-dsl-plugin

Configure Seed job

def project = 'NOA'
def process = ("git ls-remote --heads git@172.26.54.32:noa").execute()
process.in.eachLine { line ->               
    out.println(line)
    def branchName = line.split()[1].replaceAll('refs/heads/', '')
    def jobName = "${project}-branch-${branchName}".replaceAll('/','-')
    def tag = "${project}/${branchName}:latest".toLowerCase()
    def containerName = "${project}-${branchName}".toLowerCase()
    freeStyleJob(jobName) {
        steps {
            shell("git archive --format=tar.gz --remote=git@172.26.54.32:noa ${branchName} | sudo docker build -t ${tag} -")
            shell("set +e; sudo docker stop ${containerName}; sudo docker rm ${containerName}; sudo docker run -d --name ${containerName} ${tag}")
        }
    }
}

listView("${project} branches") {
    description("all branches for ${project}")
    filterBuildQueue()
    filterExecutors()
    jobs {
        regex(/NOA-branch-.+/)
    }
    columns {
        status()
        weather()
        name()
        lastSuccess()
        lastFailure()
        lastDuration()
        buildButton()
    }
}

Configure Stop Container job
Build with parameter 'branch'
tag=$(echo $branch | tr '[:upper:]' '[:lower:]')
sudo docker stop "noa-$tag"; sudo docker rm "noa-$tag";


Locally Update buildstep
Git clone git clone https://github.com/progrium/buildstep.git
Cd buildstep
sudo docker build -t progrium/buildstep .

Git clone https://github.com/tutumcloud/buildstep tutum
Cd tutum
sudo docker build -t tutum/buildstep .


Notes
Build image from git repo with branch remotely

git archive --format=tar.gz --remote=git@172.26.54.32:noa NOA-3 | \
curl --data-binary @- --header 'Content-Type: application/x-tar' --dump-header @- --no-buffer http://172.26.54.32:4243/build?nocache=1&t=noa/noa-3:latest

curl -H "Content-Type: application/json" -X POST -d '{"image":"noa/noa-3:latest"}' "http://172.26.54.32:4243/containers/create?name=noa_noa-3"


sudo docker images | grep "<none>" | cut -c 44-55 | xargs sudo docker rmi
sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm


https://github.com/mrts/git-svn-bridge


http://blog.zhangliaoyuan.com/blog/2013/10/10/gerrit-jenkins-subversion-integration/
