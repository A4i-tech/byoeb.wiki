Asha Saheli chat app runs a streamable-http MCP server on `/mcp`. MCP clients like Claude Desktop can retrieve Asha Saheli bot's capabilities (in the form of tools) and thereby communicate seamlessly through chat messages than by invoking the REST endpoints.

## Quick start
A4i-tech hosts a public instance of Asha Saheli MCP server. You may use the connection string below to connect your agents to our MCP server by plugging in your phone number below.

_New to MCP servers? Follow the steps [below](#connecting-to-asha-saheli-using-claude-desktop) to start communicating with Asha Saheli immediately._
```sh
https://khushi-baby-asha-bot-h2byfgceh7fte4ff.swedencentral-01.azurewebsites.net/mcp?phone_number=91xxxxxxxxxx
```

## Connecting to Asha Saheli using Claude Desktop
MCP clients like Claude Desktop let you specify a URL to MCP servers to fetch tools from. Claude's models then intelligently hands over relevant tasks to Asha Saheli. Download Claude Desktop → https://claude.ai/download and follow the steps below to configure Asha Saheli:
1. Click the burger icon and head over to File → Settings

   <img alt="Burger → File → Settings" src="https://github.com/user-attachments/assets/2af56d3b-4372-4559-9253-b6bad6627086" />
2. Under the **Developer** tab, select **Edit Config**. This will open the file explorer.

   <img alt="image" src="https://github.com/user-attachments/assets/59987e91-7d99-499f-8df7-ab7f26841071" />

3. Edit the `claude_desktop_config.json` file in the folder as follows, replacing the phone number field accordingly:
   ```json
   {
       "mcpServers": {
           "asha-saheli": {
               "command": "npx",
               "args": [
                   "mcp-remote",
                   "https://khushi-baby-asha-bot-h2byfgceh7fte4ff.swedencentral-01.azurewebsites.net?phone_number=91xxxxxxxxxx"
               ]
           }
       }
   }
   ```
4. Save the file. Quit Claude Desktop completely, then relaunch it.

   <img alt="Claude Desktop runs in background" src="https://github.com/user-attachments/assets/022de039-9c46-4795-a68a-8837845c2735" />

5. You should now see **asha-saheli** listed under 'Search and tools' section.

   Asha Saheli under Search & Tools             |  Asha Saheli available tools
   :-------------------------:|:-------------------------:
   ![](https://github.com/user-attachments/assets/43c109b2-b03e-44ef-b1a3-718acafa63fd)  |  ![](https://github.com/user-attachments/assets/dcc7c7bc-618f-40e5-81bf-28d71664b5d9)

## Onboarding in Asha Saheli over MCP
The general chat tool is restricted to only registered Asha users. You can perform the registration flow by executing the `Asha register user` tool. Ask your MCP client agent to register you as an Asha user.
Request to register             |  Follow up response
:-------------------------:|:-------------------------:
![](https://github.com/user-attachments/assets/85aa2475-b18d-4975-b38d-b5f2a6565096) | ![](https://github.com/user-attachments/assets/39c84aac-5a53-4e89-8029-ac1cfa67ab8d)

## Conversating with Asha Saheli
Asha Saheli is trained to answer questions relevant to Indian Community Health Workers. Ask your MCP client a question such as "What is antara injection?". It should invoke the "Asha chat" tool and relay you the response.

<img alt="Asha Saheli responding to user question 'What is Antara Injection?'" src="https://github.com/user-attachments/assets/c86356c1-1970-4371-b617-742b2c709187" />

## Self-hosting the MCP server
To run an instance of Asha Saheli locally, follow the steps below:
1. Clone the repository
   ```sh
   git clone git@github.com:A4i-tech/byoeb.git -b a4i/main
   cd byoeb/byoeb-v1/byoeb
   ```
2. Install dependencies
   ```sh
   pip install poetry
   poetry install
   ```
3. Edit `keys.env` - specify the necessary environment variables
   ```sh
    AZURE_STORAGE_CONNECTION_STRING="DefaultEndpointsProtocol=https;AccountName=..."
    AZURE_VECTOR_STORE_KEY=xxxx
    MONGO_DB_CONNECTION_STRING="mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.5.8"
    OPENAI_API_KEY="sk-xxxx"
    OPENAI_API_VERSION="2023-03-15-preview"
   ```
4. Run the chat app instance
   ```sh
   poetry run python3 byoeb/chat_app/run.py
   ```
5. The MCP server should now be running on `http://127.0.0.1/mcp`.