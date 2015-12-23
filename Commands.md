Tail log until string or timeout

    timeout 5 sh -c 'sudo docker logs -f container 2>&1 | { sed "/Started/ q" && kill $$;}'

Remove Exited containers

    sudo docker ps -a | grep "Exited" | cut -d ' ' -f 1 | xargs sudo docker rm

Remove dangling images

     sudo docker rmi $(sudo docker images --quiet --filter "dangling=true")