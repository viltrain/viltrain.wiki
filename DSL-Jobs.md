#Get Branches

	def project = 'NOA'
	def process = ("git ls-remote --heads git@172.26.54.32:noa").execute()
	process.in.eachLine { line ->               
		out.println(line)
		def branchName = line.split()[1].replaceAll('refs/heads/', '')
		def jobName = "${project}-branch-${branchName}".replaceAll('/','-')
		def tag = "${project}/${branchName}:latest".toLowerCase()
		def containerName = "${project}-${branchName}".toLowerCase()
		freeStyleJob(jobName) {
			description("<a href=\"http://${containerName}.viltrain.e-tournament.be/\">${jobName}</a>")
			scm {
			  git {
				  remote {
					  name('origin')
					  url('git@172.26.54.32:noa')
				  }
				  branch(branchName)
				  createTag(false)
			  }
			}
			steps {
				shell("set +e; sudo docker stop ${containerName}; sudo docker rm ${containerName}; exit 0")
				shell("redis-cli -h 192.168.3.1 hmset nginx \"${containerName}.viltrain.e-tournament.be\" \"172.26.54.32:8080/job/${jobName}/lastBuild/consoleText\"")
				shell("/var/jenkins_home/build.sh ${tag} .")
				shell("sudo docker run -d --name ${containerName} ${tag}")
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
			description()
			name()
			lastSuccess()
			lastFailure()
			lastDuration()
		}
	}
