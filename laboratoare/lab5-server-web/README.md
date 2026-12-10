set -e
sudo systemctl enable --now docker

if [ -d "$HOME/notes-app/.git" ]; then
  cd "$HOME/notes-app"
else
  git clone https://github.com/Klasterov/notes-app.git "$HOME/notes-app"
  cd "$HOME/notes-app"
fi

if [ ! -f .env ]; then
  cp .env.example .env
  sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=$(openssl rand -hex 16)/" .env
  sed -i "s/^JWT_SECRET=.*/JWT_SECRET=$(openssl rand -hex 32)/" .env
  sed -i "s/^PGADMIN_DEFAULT_PASSWORD=.*/PGADMIN_DEFAULT_PASSWORD=$(openssl rand -hex 16)/" .env
  chmod 600 .env
fi

sudo docker compose up -d --build
sudo docker compose ps
curl -I http://127.0.0.1:8093