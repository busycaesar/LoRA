# Workshop Setup: Fine-tune Gemma 3 with LoRA

Complete these steps **before the workshop**.

## 1. Sign up for a [Kaggle account](https://www.kaggle.com/) (if you do not have one already)

## 2. Request access to Gemma 3

Go to the [Gemma 3](https://www.kaggle.com/models/keras/gemma3) page and click the `Request Access` button. Sign the consent form. This allows you to download Gemma 3.

![The Gemma 3 page on Kaggle, with the Request Access button on the right](images/1.png)

## 3. Generate an API key

Click the profile icon in the top-right corner, then click `Your API tokens`.

![Kaggle profile menu with "Your API tokens" highlighted](images/2.png)

Under **Legacy API Credentials**, click `Create Legacy API Key`. This downloads a file called `kaggle.json` that contains your credentials. Keep it somewhere safe and do not share it.

> **Note:** Creating a new legacy key cancels any legacy key you already have. If you use Kaggle elsewhere, you will need to update it there too.

![Kaggle API Tokens settings page with the "Create Legacy API Key" button](images/3.png)

Open `kaggle.json` in a text editor. It looks like this:

```json
{ "username": "your-kaggle-username", "key": "a1b2c3..." }
```

You will need both values in step 5.

## 4. Open [this notebook](https://colab.research.google.com/github/busycaesar/LoRA/blob/Master/google-gemma/gemma-workshop.ipynb) in Google Colab

Sign in with your Google account.

## 5. Add your credentials as Colab secrets

Click the key icon (**Secrets**) in the left sidebar.

![Colab left sidebar with the Secrets (key) icon highlighted](images/4.png)

A side panel opens. Click `Add new secret` twice and add these two secrets:

| Name              | Value                                   |
| ----------------- | --------------------------------------- |
| `KAGGLE_USERNAME` | the `username` value from `kaggle.json` |
| `KAGGLE_KEY`      | the `key` value from `kaggle.json`      |

- Type the names exactly as shown. They are case-sensitive.
- Turn on the **Notebook access** toggle for both secrets.

![Colab Secrets panel with KAGGLE_USERNAME and KAGGLE_KEY added and Notebook access turned on](images/5.png)

## 7. Run the notebook

Run the cells one at a time from top to bottom (click the ▶ button on each cell, or press `Shift + Enter`).

On the first run, Colab may ask you to:

- **"Warning: This notebook was not authored by Google"**: click **Run anyway**.
- **"Grant access to secrets"**: click **Grant access**.
