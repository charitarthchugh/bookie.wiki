# Getting setup to contribute to this project

## Backend:

### Environment

1. Make sure you have [Poetry](https://python-poetry.org/docs/master/#installing-with-the-official-installer) installed & a Python version greater than 3.9 on your system.
1. Next, Run `poetry install` inside the backend folder to install development dependencies.
1. Run `poetry shell`

## Frontend:

1. Install [Flutter](https://docs.flutter.dev/get-started/install)
1. Everything for frontend is in the frontend folder. 
2. Either set up a native device or web (not an Android or iOS emulator) as we are not going to be making a mobile app in the near future.
3. Setup appropriate tooling for your editor of choice & start hacking on it!

---

# Style Guides

### Backend:

Please use Black and isort to format your code before you push. There is a Github action that will format your code if you fail to do so.

### Frontend:

Please use the built-in Dart formatter before you push.There is a GitHub Action to format your code if you fail to do so.

### Commits:

- As of [3ae67b8](https://github.com/charitarthchugh/bookie/pull/5/commits/3ae67b844ebcad494a47aa0f3f9ec56635512f7c), this project follows [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Try to have as much of a linear commit history as possible.
