# Zephyr stm32 worksapce template
You can use this project as a template when working with zephy, it provides a template Dockerfile and docker-compose.yml 
> note this project is under development
## Project structure 
```bash
├── docker-compose.yml
├── Dockerfile.stm32
├── readme.md
├── scripts
│   ├── entrypoint.sh
│   ├── stm32
│   │   └── west.yml
│   └── zephyr.code-workspace
└── workspace
    ├── apps
    │   └── hello_world
    ├── boards
    ├── build
    ├── modules
    └── west.yml
```
> For now you need t create these directories apps, boards ,modules build 

```bash 
cd workspace 
mkdir apps boards  modules build 
```

## Usage: 

- build docker container 
to build the docker image 

```bash 
docker compose build 
```


## setup  
- we can use the docker compose

```bash
# Start container
docker compose up -d

# Attach to running container (interactive mode)
docker compose exec zephyr /bin/bash
```

- using the vscode container extention you can attach vscode to the zephyr conatiner and start working 


- to close the container
```bash 
docker compose down 
```
## 
## Refrences 
- [link](https://github.com/ShawnHymel/introduction-to-zephyr/blob/main/workspace/west.yml)