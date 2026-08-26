Signup roster — two Docker containers
=====================================

The API and Postgres both run in Compose. Do not run app.py on the host.

  git clone https://github.com/timcarrender04/docker-roster-lab.git
  cd docker-roster-lab
  docker compose up -d --build

Then open http://localhost:8080

Follow START.txt. SPEC.txt is the pass bar. Fill RESEARCH.txt.

Requires Docker Engine and VS Code connected to the same Linux as the
daemon (WSL or SSH).
