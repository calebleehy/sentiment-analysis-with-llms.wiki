This section details additional features that users can use to extend this project.
## jupyterlab: 
Causes cross-platform dependency conflicts that we ran out of time to resolve. in particular the pywin32 and pywinpty sub-dependencies. If you do want to get it working, here is what you can do:

	OPTIONAL if you want a more sandbox environment to play around: 
	- install, start jupyterlab
	> pipenv run python -m jupyterlab
	- start local inference server
	> pipenv run python -m llama_cpp.server --model .\model\mistral-7b-instruct-v0.2.Q5_K_M.gguf