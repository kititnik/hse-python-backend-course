PIP := .venv/bin/pip
PYTHON3 := .venv/bin/python3
TESTS := .venv/bin/pytest -v ./test_controllers.py

.PHONY: clear install_requirements run

run: install_requirements
	${PYTHON3} server.py

clear:
	rm -rf .venv

.venv:
	python3 -m venv .venv

install_requirements: .venv
	${PIP} install -r requirements.txt

test:
	${TESTS}
