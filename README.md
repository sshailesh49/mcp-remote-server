# 1 Install system prerequisites (Ubuntu)
  sudo apt update
  sudo apt install -y python3 python3-venv python3-pip curl


# Check Python version (must be ≥ 3.10):

  python3 --version

# 2️ Install uv (recommended)

Note : uv is faster and cleaner than pip + venv.

  curl -LsSf https://astral.sh/uv/install.sh | sh


# Reload shell:

  source ~/.bashrc

# Verify:

  uv --version

# 3️ Create project directory

  mkdir remote-server
  cd remote-server

# 4 Initialize project (optional but clean)
  uv init .    
    
  this creates:  pyproject.toml  .python-version (optional)
   
   




#  5  Add depandancy in .toml file 

       ''' [project]
       name = "remote-server"
       version = "0.1.0"
       requires-python = ">=3.10"

      dependencies = [
           "fastmcp>=2.14.1",
       ]
    ...

# 6 Install dependencies (THIS is the uv command)
  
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

#  7 Confirm:

    which python

 

    /home/ram/remote-server/.venv/bin/python   # You should see something like:




#  8 Verify FastMCP installed:

python -c "import fastmcp; print(fastmcp.__version__)"

# 9  Create main.py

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

##  10 Run server (uv only)

# Option A – via activated venv

   uv run python main.py

# Option B – without activating venv (recommended)

  uv run main.py

#  Verify installation packages  (uv only)
   uv pip list
