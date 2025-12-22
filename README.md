# 1️⃣ Install system prerequisites (Ubuntu)
     sudo apt update
     sudo apt install -y python3 python3-venv python3-pip curl


# Check Python version (must be ≥ 3.10):

     python3 --version

# 2️⃣ Install uv (recommended)

Note : uv is faster and cleaner than pip + venv.

      curl -LsSf https://astral.sh/uv/install.sh | sh


# Reload shell:

     source ~/.bashrc

# Verify:

    uv --version

# 3️⃣ Create project directory

    mkdir remote-server
    cd remote-server

#  Initialize project (optional but clean)
    uv init .    
    
  this creates:  pyproject.toml  .python-version (optional)
   
   




#    Add depandancy in .toml file 

       ''' [project]
       name = "remote-server"
       version = "0.1.0"
       requires-python = ">=3.10"

      dependencies = [
           "fastmcp>=2.14.1",
       ]
    ...

# Install dependencies (THIS is the uv command)
  
     uv sync 

  ,,, What this does

    ✔ Creates .venv/ automatically
    ✔ Installs all dependencies
    ✔ Generates uv.lock
    ✔ Uses correct Python version
 ,,,

#               OR  

###################################################################

# optional  Create virtual environment using uv

     uv venv


This creates:

  .venv/


# Activate it:

    source .venv/bin/activate

#  add packeges in venv

      uv add fastmcp
 
#  Install dependencies from pyproject.toml

     uv pip install -r pyproject.toml
   
############################################################

# Confirm:

     which python

 

/home/ram/remote-server/.venv/bin/python   # You should see something like:




# Verify FastMCP installed:

    python -c "import fastmcp; print(fastmcp.__version__)"

7️⃣ Create main.py

     vim main.py


# Paste your corrected & compatible code 

            from fastmcp import FastMCP
            import random
            import json

            # Create the FastMCP server instance
            mcp = FastMCP("Simple Calculator Server")

            # Tool: Add three numbers
            @mcp.tool
            def add(a: int, b: int, c: int) -> int:
                """Add three numbers together."""
                return a + b + c

            # Tool: Generate a random number
            @mcp.tool
            def random_number(min_val: int = 1, max_val: int = 100) -> int:
                """Generate a random number within a range."""
                return random.randint(min_val, max_val)

            # Resource: Server information
            @mcp.resource("info://server")
            def server_info() -> str:
                info = {
                    "name": "Simple Calculator Server",
                    "version": "1.0.0",
                    "description": "A basic MCP server with math tools",
                    "tools": ["add", "random_number"],
                    "author": "Ram"
                }
                return json.dumps(info, indent=2)

            if __name__ == "__main__":
               #  mcp.run()   #  for stdio
               mcp.run(transport="http", host="0.0.0.0", port=8000)    #   for stream-http


    Save and exit.

#  Run server (uv only)

# Option A – via activated venv

      uv run python main.py

# Option B – without activating venv (recommended)

     uv run main.py

#  Verify installation packages  (uv only)

     uv pip list 

####################################################################################################################################################################################################################################################################

#  Step-by-Step FastMCP Setup (No uv)
# 1️ Install system prerequisites
     sudo apt update
     sudo apt install -y python3 python3-venv python3-pip curl


# Check Python version (must be ≥ 3.10):

     python3 --version

## 2️ Create project directory
      mkdir remote-server
      cd remote-server

## 3️ Create virtual environment

     python3 -m venv .venv


Activate it:

    source .venv/bin/activate

## 4 Verify:

    which python


You should see something like:

   /home/ram/remote-server/.venv/bin/python

## 4️ Install FastMCP
    pip install --upgrade pip
    pip install fastmcp>=2.14.1


Verify installation:

    python -c "import fastmcp; print(fastmcp.__version__)"

## 5️ Create main.py

    vim main.py


# Paste your FastMCP code:
    ,,,
        from fastmcp import FastMCP
        import random
        import json

        # Create the FastMCP server instance
        mcp = FastMCP("Simple Calculator Server")

        # Tool: Add three numbers
        @mcp.tool
        def add(a: int, b: int, c: int) -> int:
            return a + b + c

        # Tool: Generate a random number
        @mcp.tool
        def random_number(min_val: int = 1, max_val: int = 100) -> int:
            return random.randint(min_val, max_val)

        # Resource: Server information
        @mcp.resource("info://server")
        def server_info() -> str:
            return json.dumps({
                "name": "Simple Calculator Server",
                "version": "1.0.0",
                "tools": ["add", "random_number"],
                "author": "Ram"
            }, indent=2)

        if __name__ == "__main__":
            # For standard input/output STDIO 
            # mcp.run()
            # For HTTP streaming
            mcp.run(transport="http", host="0.0.0.0", port=8000)
    ,,,

Save and exit.

## 6️ Run your MCP server

    python main.py


You should see:

INFO  FastMCP server running
INFO  Tools registered: add, random_number
INFO  Resources registered: info://server

## 7️ Verify dependencies (optional)

     pip list


Check that fastmcp is installed.





To deactivate venv:

     deactivate

     
####################################################################################################################################################################################################################################################################


## USE CURSOR  for testing  and Deploy  https://fastmcp.cloud/
  
        ,,, {
        "mcpServers": {

            "remote-server": {
            "transport": "http",
            "url": "https://bluech-remote-mcp-server.fastmcp.app/mcp"
            }  
        }
        }


        {
        "mcpServers": {
            "local-mcp": {
            "transport": "stdio",
            "command": "/mnt/c/agya/mcp/remote-server/.venv/bin/python3",
            "args": [
                "/mnt/c/agya/mcp/remote-server/main.py"
            ],
            "cwd": "/mnt/c/agya/mcp/remote-server"
            }
        }
        }
,,,


# 1️⃣ Install system prerequisites (Ubuntu)
  sudo apt update
  sudo apt install -y python3 python3-venv python3-pip curl


# Check Python version (must be ≥ 3.10):

  python3 --version

# 2️⃣ Install uv (recommended)

Note : uv is faster and cleaner than pip + venv.

  curl -LsSf https://astral.sh/uv/install.sh | sh


# Reload shell:

  source ~/.bashrc

# Verify:

  uv --version

# 3️⃣ Create project directory

  mkdir remote-server
  cd remote-server

#  Initialize project (optional but clean)
  uv init .    
    
  this creates:  pyproject.toml  .python-version (optional)
   
   




#    Add depandancy in .toml file 

       ''' [project]
       name = "remote-server"
       version = "0.1.0"
       requires-python = ">=3.10"

      dependencies = [
           "fastmcp>=2.14.1",
       ]
    ...

# Install dependencies (THIS is the uv command)
  
   uv sync 

  ,,, What this does

    ✔ Creates .venv/ automatically
    ✔ Installs all dependencies
    ✔ Generates uv.lock
    ✔ Uses correct Python version
 ,,,

#               OR  

###################################################################

# optional  Create virtual environment using uv

   uv venv


This creates:

.venv/


# Activate it:

source .venv/bin/activate

#  add packeges in venv

  uv add fastmcp
 
#  Install dependencies from pyproject.toml

  uv pip install -r pyproject.toml
   
############################################################

# Confirm:

 which python

 

/home/ram/remote-server/.venv/bin/python   # You should see something like:




# Verify FastMCP installed:

python -c "import fastmcp; print(fastmcp.__version__)"

7️⃣ Create main.py

   vim main.py


# Paste your corrected & compatible code 

            from fastmcp import FastMCP
            import random
            import json

            # Create the FastMCP server instance
            mcp = FastMCP("Simple Calculator Server")

            # Tool: Add three numbers
            @mcp.tool
            def add(a: int, b: int, c: int) -> int:
                """Add three numbers together."""
                return a + b + c

            # Tool: Generate a random number
            @mcp.tool
            def random_number(min_val: int = 1, max_val: int = 100) -> int:
                """Generate a random number within a range."""
                return random.randint(min_val, max_val)

            # Resource: Server information
            @mcp.resource("info://server")
            def server_info() -> str:
                info = {
                    "name": "Simple Calculator Server",
                    "version": "1.0.0",
                    "description": "A basic MCP server with math tools",
                    "tools": ["add", "random_number"],
                    "author": "Ram"
                }
                return json.dumps(info, indent=2)

            if __name__ == "__main__":
               #  mcp.run()   #  for stdio
               mcp.run(transport="http", host="0.0.0.0", port=8000)    #   for stream-http


    Save and exit.

#  Run server (uv only)

# Option A – via activated venv

   uv run python main.py

# Option B – without activating venv (recommended)

  uv run main.py

#  Verify installation packages  (uv only)
   uv pip list 

####################################################################################################################################################################################################################################################################

#  Step-by-Step FastMCP Setup (No uv)
# 1️ Install system prerequisites
   sudo apt update
   sudo apt install -y python3 python3-venv python3-pip curl


# Check Python version (must be ≥ 3.10):

  python3 --version

## 2️ Create project directory
    mkdir remote-server
    cd remote-server

## 3️ Create virtual environment

   python3 -m venv .venv


Activate it:

   source .venv/bin/activate

## 4 Verify:

which python


You should see something like:

  /home/ram/remote-server/.venv/bin/python

## 4️ Install FastMCP
    pip install --upgrade pip
    pip install fastmcp>=2.14.1


Verify installation:

  python -c "import fastmcp; print(fastmcp.__version__)"

## 5️ Create main.py

  vim main.py


# Paste your FastMCP code:
    ,,,
        from fastmcp import FastMCP
        import random
        import json

        # Create the FastMCP server instance
        mcp = FastMCP("Simple Calculator Server")

        # Tool: Add three numbers
        @mcp.tool
        def add(a: int, b: int, c: int) -> int:
            return a + b + c

        # Tool: Generate a random number
        @mcp.tool
        def random_number(min_val: int = 1, max_val: int = 100) -> int:
            return random.randint(min_val, max_val)

        # Resource: Server information
        @mcp.resource("info://server")
        def server_info() -> str:
            return json.dumps({
                "name": "Simple Calculator Server",
                "version": "1.0.0",
                "tools": ["add", "random_number"],
                "author": "Ram"
            }, indent=2)

        if __name__ == "__main__":
            # For standard input/output STDIO 
            # mcp.run()
            # For HTTP streaming
            mcp.run(transport="http", host="0.0.0.0", port=8000)
    ,,,

Save and exit.

## 6️ Run your MCP server

   python main.py


You should see:

INFO  FastMCP server running
INFO  Tools registered: add, random_number
INFO  Resources registered: info://server

## 7️ Verify dependencies (optional)
pip list


Check that fastmcp is installed.

## 8️ Project structure
remote-server/



To deactivate venv:

deactivate
####################################################################################################################################################################################################################################################################


## USE CURSOR  for testing  and Deploy  https://fastmcp.cloud/
  
        ,,, {
        "mcpServers": {

            "remote-server": {
            "transport": "http",
            "url": "https://bluech-remote-mcp-server.fastmcp.app/mcp"
            }  
        }
        }


        {
        "mcpServers": {
            "local-mcp": {
            "transport": "stdio",
            "command": "/mnt/c/agya/mcp/remote-server/.venv/bin/python3",
            "args": [
                "/mnt/c/agya/mcp/remote-server/main.py"
            ],
            "cwd": "/mnt/c/agya/mcp/remote-server"
            }
        }
        }

,,,


########################################################################################################################
# TEST LOCAL

########################################################################################################################

# create  a Docker Images :

     docker build --no-cache -t server-mcp-uv .

# create a docker Container :

     docker run -d -p 8000:8000 --name fastmcp fastmcp-uv



# You want to expose http://localhost:8000 using Ngrok (from WSL / Ubuntu).



#  Install Ngrok in WSL (Ubuntu)

    curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
           | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
           

    echo "deb https://ngrok-agent.s3.amazonaws.com buster main" \
        | sudo tee /etc/apt/sources.list.d/ngrok.list

    sudo apt update
    sudo apt install -y ngrok


# Verify:

    ngrok version

#  Add your Ngrok Auth Token (IMPORTANT)

      Go to  https://dashboard.ngrok.com/get-started/your-authtoken

      Copy your token

# Run:

    ngrok config add-authtoken YOUR_TOKEN_HERE

-----------------------------------------------------------------------------------------------------------
 #  Start Your MCP Server (port 8000)



    python main.py


# Make sure you see something like:

    Running on http://0.0.0.0:8000


# Check locally:

         curl http://localhost:8000
-----------------------------------------------------------------------------------------------------------------------------------------

#  Expose localhost:8000 using Ngrok

    ngrok http 8000

 # Use the Public Ngrok URL 

   You will see output like:

   Forwarding  https://abcd-12-34-56.ngrok-free.app -> http://localhost:8000


 Your MCP server is now live at:

https://abcd-12-34-56.ngrok-free.app/mcp
  
