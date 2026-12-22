# Visual testing with Selenium and Applitools

Visual checks of the [Automation Bookstore](https://automationbookstore.dev/) demo site, written in Python with Selenium, pytest and Applitools Eyes. One test checks the search bar and the other checks the whole window.

## Setup

You need Python 3.10 or later, Chrome and an [Applitools](https://applitools.com/) account.

```sh
git clone https://github.com/awais-manzoor110/selenium_visual_testing.git
cd selenium_visual_testing
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

On Windows, activate the environment with `.venv\Scripts\activate`.

Open `.env` and replace `your-api-key` with your Applitools API key. Git ignores `.env`, so the key stays on your machine.

## Run

From the repository root:

```sh
python -m pytest tests
```

The first run saves the baseline images in Applitools. Later runs are compared with them.
