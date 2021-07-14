**Welcome to the my-template-dot-net-api-project wiki!**
I would like to add how to set up project follow my style step by step in this project.
It will help me to remember everything I do and give me the ability to improve it.

1. <ProjectName>.Api 
<Type of project>: web api
This project will act as gateway
- Define controller here
- Call Mediator action to command/query

2. <ProjectName>.Api.Core or <ProjectName>.Application
<Type of project>: Library
This project will act as Application layer
- Provide command/query handler to api
- Provide service to handle for query
- Provide service to handle some basic action for api
