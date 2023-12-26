1. Run all tests
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest      
![Screenshot 2023-12-26 at 1 03 35 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/f6b7358b-a947-4199-8132-9970f7da83be)

2. Run with console
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest -s
![Screenshot 2023-12-26 at 1 07 51 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/9a9066dd-87a8-4b70-a5ec-e2d2661c0f42)

3. Run with details view
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest -v
![Screenshot 2023-12-26 at 1 09 39 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/b013d1f1-0d6a-4e21-bda2-33c41a1f05ec)

4. Run with console and details view
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest -v -s
![Screenshot 2023-12-26 at 1 11 21 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/1da2d0cf-5e1e-497c-9ce4-113099dddc40)

5. Run with mark
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest -v -s -m smoke
![Screenshot 2023-12-26 at 1 12 56 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/a94b3701-d0f9-4921-8ae4-23f7351eb64b)

6. html report
(venv) ➜  pytest_ih_2023 git:(main) ✗ pip install pytest-html
(venv) ➜  pytest_ih_2023 git:(main) ✗ pip install --upgrade pip
(venv) ➜  pytest_ih_2023 git:(main) ✗ pytest --html=report.html
![Screenshot 2023-12-26 at 1 15 09 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/0a34e9a0-6b29-49d6-9d31-bcd3f3ad414b)

![Screenshot 2023-12-26 at 1 15 53 PM](https://github.com/ivannaht/pytest_ih_2023/assets/59062196/b2649a30-ed40-4191-b206-e10bfc574350)
