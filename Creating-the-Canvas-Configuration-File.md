Two of the four applications in the **Portfolio Calculator** require access to Canvas in order to download assessment results from the Unit Gradebook. In order to do so you will need to create a Canvas API Token and save it into a local TOML file. This file is used by the applications to manage access to Canvas on your behalf.

> [!NOTE]
> Some Canvas accounts will only allow you to create a token with a short lifespan, you may need to recreate the token for longer term usage.

# Create the Token

Programmatic access to Canvas can be done via a Canvas API Token, the token must be generated from within Canvas.

After logging in to Canvas, you can create the Token by:

### 1) Enter Account Settings

Click on **Account** at the top left of the Canvas page

Select **Settings** from the menu that appears

### 2) Choose to Create a Token

Scroll to the bottom of the **Approved Integrations** section and select **+ New access token**

### 3) Set Token properties and Generate Token

On the page to create a new token:

- Provide a **Purpose** for the Access Token. This can be whatever you like but you can call it **Portfolio Calculator** if you have no imagination
- Set **Expires** as the Token expiry date. If available you can set the expiry to never. Alternatively setting another date may require you to regenerate the token at some point 
- Click on **Generate Token**

> [!WARNING]
> The Token itself **MUST** be kept private. This token will allow any application or user to access all of your Canvas Shells and update or
> change anything. Do **NOT** provide this token to other people or students. Do **NOT** save this token in a shared directory.

> [!WARNING]
> Do not navigate from this screen until you have made a local copy of your Token. Once you exit this screen, Canvas will **NOT** allow you
> to view it again. Use the instructions from the next section to save the token to a local file.
 
# Create the Canvas Token TOML File

You will need to save the token created in the previous section to a local file in order for the **Portfolio** applications to use. A template for the file is provided at: [Canvas Token Template file](https://github.com/jason-but/swinburne-portfolio-calculator/blob/master/canvas_template.toml)

Alternatively, a copy of the file contents is provided below.
```toml
# ── Canvas API Token Details ───────────────────────────────────────────────
#
# File containing your Canvas API Token to allow the portfolio calculator to
# access Canvas and download/upload information on your behalf
# ───────────────────────────────────────────────────────────────────────────
# Generate your Canvas Token as per instructuctions and paste between the quotes below, then delete this line
canvas_token = "paste-token-here"
```

> [!WARNING]
> - Do **NOT** share the contents of this file with anybody.
> - Make sure you copy **ALL** characters of the Token, and do **NOT** include any extra spaces.
> - Do **NOT** delete the quotes `"` surrounding the actual token string from the template file.

> [!TIP]
> The name of this file is not important, but it is recommended to give it the filename extenstion `.toml` to avoid confusion. Good
> suggestions for this filename:
> 1. `canvas.toml`
> 2. `canvas_token.toml`

> [!TIP]
> If you are involved in multiple Portfolio Units, you can re-use this one token file for all these Units.

# Revoking a Canvas API Token

You can revoke your Token at any time via the **Accounts->Settings** page.

You may wish to do this if your token is compromised or lost, or if you no longer need it.
