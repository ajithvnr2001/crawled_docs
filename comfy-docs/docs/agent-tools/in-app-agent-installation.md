---
url: https://docs.comfy.org/agent-tools/in-app-agent-installation/
title: Get Started with Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:52.715500+00:00
---

# Get Started with Comfy Agent - ComfyUI

> Source: https://docs.comfy.org/agent-tools/in-app-agent-installation/

## On this page

Back to top

  * Choose your setup
    * Comfy Desktop
    * Git or portable ComfyUI
  * Make your first image
    * Open the Agent
    * Build a workflow
    * Generate the image
    * Make a change
  * Turn off the Agent
  * Troubleshooting
    * The Agent button is missing
    * The Agent is unavailable on first launch
    * The Agent cannot edit the workflow I expected
    * The Agent asks for an input
    * I cannot find a local conversation in Cloud
  * Next steps



Comfy Agent

# Get Started with Comfy Agent

Copy pageCopy page

Open Comfy Agent in Comfy Cloud or Comfy Desktop.

Copy pageCopy page

## Choose your setup

You need a Comfy account.

  * **Comfy Cloud:** [Sign in to Cloud](https://cloud.comfy.org). No local installation is needed.
  * **Comfy Desktop:** Available on Windows and Apple Silicon Macs.
  * **Git or portable ComfyUI:** Turn on the Agent panel with a launch flag.



### Comfy Desktop

  1. [Update Comfy Desktop](https://docs.comfy.org/installation/update_comfyui) to 1.2.4 or later.
  2. Select **Agent** at the top right.
  3. Read the **Meet Comfy Agent** notice and select **Agree and continue with sign in**.
  4. Sign in to your Comfy account.

![Meet Comfy Agent notice: 1 Agree and continue with sign in, 2 Skip for now](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_consent.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=c6688a5d16a7574762ff91b28a800051)

  1. **Agree and continue with sign in** : accept the notice and sign in to your Comfy account.
  2. **Skip for now** : close the notice without signing in.

The Agent is not yet available on Intel Macs, Windows on ARM, or Windows PCs with Smart App Control turned on. Older ComfyUI versions do not include it. Local Agent requests use your Comfy Credits. See [What it costs](https://docs.comfy.org/agent-tools/in-app-agent#what-it-costs).

### Git or portable ComfyUI

For a Git install, run these commands from the ComfyUI folder, in the Python environment you use for ComfyUI:
    
    
    git fetch --tags && git checkout v0.47.2
    pip install -r requirements.txt
    pip install "comfy-agent[go-nonfree]"
    python main.py --enable-agent
    

For the Windows portable build, update it to v0.47.2 or later, then run these from the portable folder:
    
    
    python_embeded\python.exe -m pip install "comfy-agent[go-nonfree]"
    python_embeded\python.exe -s ComfyUI\main.py --enable-agent
    

Keep the `[go-nonfree]` extra. Without it, the Agent shows **Agent unavailable**. Open ComfyUI in your browser, open the Agent panel, and sign in.

## Make your first image

### Open the Agent

Open a blank workflow, then select **Agent** at the far right of the tab bar, next to your avatar. Read and accept the consent notice if prompted. Use **Choose a workflow** in the Agent panel to select the blank workflow. ![Comfy Agent panel open next to an empty canvas: 1 Agent button, 2 message box, 3 Run permissions, 4 Send](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_panel_open.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=25e8e0f063cf6bf5a12a691f6e41594a)

  1. **Agent** (top right, next to your avatar): opens the Agent panel.
  2. **Message box** : describe what you want to build or change.
  3. **Run permissions** : choose whether the Agent asks before running a workflow.
  4. **Send** : send the request to the Agent.



### Build a workflow

Send this message:

> Build a text-to-image workflow for a red sneaker on a neutral gray background. Use an available model and include a Save Image node. Check the workflow for errors, but don’t run it yet.

The Agent builds the workflow on the canvas, fills in the prompt and model settings, and checks the node connections and required inputs. You should see a connected workflow ending in a **Save Image** node. If the Agent reports a missing model or file, supply it or ask for an alternative available in your installation. Ask it to check the workflow again before continuing.

### Generate the image

Open **Run permissions** next to the message box and choose **Ask**. Select **Save changes** if it appears. ![Run permissions menu: 1 Ask before a workflow runs, 2 Auto-run without approval](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_run_permissions.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=45b4cb932b9fbfe3f2e7950a4dfd1aba)

  1. **Ask before a workflow runs** : the Agent asks for approval before each run.
  2. **Auto-run without approval** : the Agent runs workflows without asking.

Send “Run this workflow.” When the Agent asks for approval, select **Run**. Select **Cancel** instead if you do not want to start that run. When generation finishes, the Agent returns the output in the conversation. The image also appears in the **Save Image** node. Right-click the image there to save it to your computer.

### Make a change

Send “Change the background to white and keep the model and other settings.” The Agent updates the existing workflow. Ask it to run again to compare the result.

## Turn off the Agent

  * **Comfy Desktop 1.2.5 or later:** Open [**Desktop settings**](https://docs.comfy.org/installation/desktop/usage/settings#preferences), and on the **Preferences** tab under **App behavior** , turn off **Comfy Agent**. The change takes effect the next time you start ComfyUI. Turn it back on the same way.
  * **Git or portable ComfyUI:** Start ComfyUI without `--enable-agent`.
  * **Comfy Cloud:** There is no off switch. The Agent only works when you send it a message.

![Desktop settings on the Preferences tab: 1 Preferences, 2 App behavior, 3 Comfy Agent](https://mintcdn.com/dripart/IWV5s0YqavgW30CO/images/agent_tools/desktop_settings_agent_toggle.png?fit=max&auto=format&n=IWV5s0YqavgW30CO&q=85&s=103d96300309c3625910a58048cd415e)

  1. **Desktop settings** : opens the settings window.
  2. **Preferences** tab, **App behavior** section: where the Agent switch lives.
  3. **Comfy Agent** : turn it off here; the change applies the next time ComfyUI starts.



## Troubleshooting

### The Agent button is missing

Sign in to your Comfy account. In Comfy Desktop, [update the application](https://docs.comfy.org/installation/update_comfyui) and restart it. Check that your computer is not in the unsupported list under Comfy Desktop. If the button is still missing, contact [support](https://docs.comfy.org/support/contact-support).

### The Agent is unavailable on first launch

The Agent download may not have finished. Quit Comfy Desktop completely and open it again. For a Git or portable install, check that you installed `comfy-agent[go-nonfree]`.

### The Agent cannot edit the workflow I expected

Choose the intended workflow in the Agent panel, then send your message again. See [Choose which workflow to edit](https://docs.comfy.org/agent-tools/in-app-agent#choose-which-workflow-to-edit).

### The Agent asks for an input

Select **Attach a file** or drag the requested file into the message box, then ask the Agent to continue.

### I cannot find a local conversation in Cloud

Local and Cloud history are separate. See [Data and privacy](https://docs.comfy.org/agent-tools/in-app-agent-data-privacy#chat-history-and-sync).

## Next steps

## Edit an existing workflow

Change prompts, models, or processing steps.

## Save a reusable skill

Remember instructions for future requests.

See [Data and privacy](https://docs.comfy.org/agent-tools/in-app-agent-data-privacy) to learn where messages, files, and conversations are stored.

Last modified on December 10, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/agent-tools/in-app-agent-installation.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agent-tools/in-app-agent-installation)

[Overview](https://docs.comfy.org/agent-tools/in-app-agent)[Agent skills](https://docs.comfy.org/agent-tools/in-app-agent-skills)
