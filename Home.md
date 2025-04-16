エラー

ython webui.py --ip 127.0.0.1 --port 7788
INFO     [browser_use] BrowserUse logging setup complete with level info
INFO     [__main__] Total registered components: 27
* Running on local URL:  http://127.0.0.1:7788

To create a public link, set `share=True` in `launch()`.
/Users/kanonhara/.venv/lib/python3.11/site-packages/browser_use/agent/message_manager/views.py:59: LangChainBetaWarning: The function `load` is in beta. It is actively being worked on, so the API may change.
  value['message'] = load(value['message'])
INFO     [agent] 🚀 Starting task: go to google.com and type 'OpenAI' click search and give me the first url
INFO     [src.agent.custom_agent] 
📍 Step 1
WARNING  [agent] ❌ Result failed 1/3 times:
 Rate limit reached. Waiting before retry.
INFO     [src.agent.custom_agent] 
📍 Step 1
WARNING  [agent] ❌ Result failed 2/3 times:
 Rate limit reached. Waiting before retry.
INFO     [src.agent.custom_agent] 
📍 Step 1
WARNING  [agent] ❌ Result failed 3/3 times:
 Rate limit reached. Waiting before retry.
ERROR    [src.agent.custom_agent] ❌ Stopping due to 3 consecutive failures
INFO     [agent] Created GIF at agent_history.gif