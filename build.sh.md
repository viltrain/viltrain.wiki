	#!/bin/bash
	# 1 noa/noa-3:latest
	# 2 path

	sudo docker build -t $1 $2

	old_cmd=$(sudo docker inspect -f "CMD {{json .Config.Cmd }}" $1)
	old_entry=$(sudo docker inspect -f "ENTRYPOINT {{json .Config.EntryPoint }}" $1)

	container_id=$(sudo docker run -d --entrypoint="/build/builder" -v /tmp/cache:/tmp/cache $1)

	echo "Old CMD: $old_cmd, Old ENTRYPOINT $old_entry"
	echo "Tracking build for $container_id"

	sudo docker logs -f $container_id

	echo "Committing"

	sudo docker commit --change='ENTRYPOINT ["/exec"]' --change="$old_cmd" $container_id $1