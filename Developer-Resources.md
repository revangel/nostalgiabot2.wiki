Here you'll find some (hopefully) useful resources for Nostalgiabot II (NB2) development.

# Onboarding
Howdy. In this section, you'll learn how to get up and running with NB2.

## Tech Stack
NB2 is a simple Flask app. You should be familiar with these technologies:

- [Python](https://www.python.org/), specifically 3.6
- [Flask](https://flask.palletsprojects.com/en/1.1.x/)
- [Flask-RESTful](https://flask-restful.readthedocs.io/en/latest/)

## Getting Started
First, ensure that you have Python 3.6 installed. Get it [here](https://www.python.org/downloads/) for your specific OS. 

Also ensure that you have [pip](https://pypi.org/project/pip/) installed - depending on your OS, you may have to install this manually.

To make organizing your [virtual environments](https://docs.python.org/3/tutorial/venv.html) easier, we recommend using [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/). If you've installed it correctly, you should be able to run commands such as `lsvirtualenv` without any errors.

You can now make a virtual environment for NB2 by running the following:
```
mkvirtualenv nb2 -p python3
```

If that worked, you can enter your newly created virtual env by running:
```
workon nb2
```

Now that you're in the virtual env, you can install the dependencies by running:
```
pip install -r requirements/dev
```

## Running NB2
To run NB2, simply run the following in the project's root:
```
flask run
```

You should now see a url in your console pointing you to where NB2 is running
