REPO_ROOT ?= $(shell git rev-parse --show-toplevel 2>/dev/null)
AWSX_BIN ?= $(if $(REPO_ROOT),$(REPO_ROOT)/oso-infra/awsx,awsx)
export PATH := $(dir $(AWSX_BIN)):$(PATH)

serve:
	venv/bin/python main.py

database:
	docker-compose up

setup:
	python3 -m venv venv
	venv/bin/pip install -r requirements.txt

migrate:
	venv/bin/python -m alembic -c db/alembic.ini upgrade head

migration-sql:
	@if [ -z "$(FROM)" ] || [ -z "$(TO)" ]; then \
		echo "Usage: make migration-sql FROM=<from_revision> TO=<to_revision>"; \
		exit 1; \
	fi
	venv/bin/python -m alembic -c db/alembic.ini upgrade $(FROM):$(TO) --sql

ecr-login:
	awsx ecr get-login-password --region "$$AWS_REGION" | docker login --username AWS --password-stdin "$$AWS_ACCOUNT_ID.dkr.ecr.$$AWS_REGION.amazonaws.com"

ecr-build:
	docker build -t "$$ECR_REPO_URL:$$IMAGE_TAG" .

ecr-push:
	docker push "$$ECR_REPO_URL:latest"
