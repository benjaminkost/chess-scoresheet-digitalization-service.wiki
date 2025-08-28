# Folder Structure
```
├── README.md
├── Dockerfile
├── docker-compose.yaml
├── .env
├── .gitignore
├── pyproject.toml
├── src
│ ├── main.py
│ ├── repository
│ │ ├── implementations
│ │ │ ├── AWS_DynamoDB
│ │ │ │ ├── init.py
│ │ │ │ └── awsdynamodb_UserRepository.py
│ │ │ ├── AWS_RDS
│ │ │ └── PostgreSQL
│ │ │ ├── init.py
│ │ │ └── postgres_UserRepository.py
│ │ └── interfaces
│ │ ├── init.py
│ │ └── interface_UserRepository.py
│ ├── routes
│ │ ├── UserController.py
│ │ └── init.py
│ ├── schemas
│ │ ├── UserSchemas.py
│ │ └── init.py
│ └── service
│ ├── UserService.py
│ ├── init.py
│ └── utils.py
```

# References
## Links
- 
## Sources
- https://blog.devops.dev/building-enterprise-python-microservices-with-fastapi-in-2025-3-10-project-setup-1113658c9f0e
- https://github.com/NitheshSinghSanjay/Structuring-Microservices-Projects