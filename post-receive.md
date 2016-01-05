	#!/bin/bash

	while read oldrev newrev refname; do
	  echo "oldrev $oldred"
	  echo "newrev $newrev"
	  echo "refname $refname"
	  echo

	  echo "http://172.26.54.32:8080/git/notifyCommit?url=172.26.54.32:noa&branches=$refname&sha1=$newrev"
	  #curl "http://172.26.54.32:8080/git/notifyCommit?url=172.26.54.32:noa&branches=$refname&sha1=$newrev"
	  if [ "$refname" = "refs/heads/master" ]; then
		echo "Building master...."
	  else
		if [ "$newrev" =  "0000000000000000000000000000000000000000" ]; then
		  echo "Branch deleted..."
		  curl "http://172.26.54.32:8080/job/Get%20Branches/build?delay=0sec"
		  curl -X POST "http://172.26.54.32:8080/job/Stop%20Container/buildWithParameters?delay=0sec&branch=$branchName"
		else
		  newBranch=$(git branch --contains "$(git log --pretty=%P -n 1 $newrev)" | wc -l)
		  if [ $newBranch -eq 2 ]; then
			echo "New branch..."
			curl "http://172.26.54.32:8080/job/Get%20Branches/build?delay=0sec"
		  else
			branchName=$(echo "$refname" | sed 's/refs\/heads\///')
			echo "Building $branchName...."
			curl "http://172.26.54.32:8080/job//NOA-branch-$branchName/build?delay=0sec"
		  fi
		fi
	  fi
	done