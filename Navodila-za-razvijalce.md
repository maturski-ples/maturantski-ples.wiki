# Navodila za razvijalce

## Zagon

```
cp .env.example .env
docker compose up --build
```

- aplikacija: http://localhost:5000
- stanje baze: http://localhost:5000/health
- Adminer: http://localhost:8080 (sistem PostgreSQL, strežnik `db`, ostalo iz `.env`)

Po spremembi kode ustavi s `Ctrl+C` in zaženi še enkrat.

## Testi

```
pip install -r requirements.txt
pytest
```

Testi se zaženejo tudi na GitHubu ob vsakem pushu.

## Pogoste težave

- `port is already allocated`: na tem portu že nekaj teče, poglej `docker ps` in ustavi z `docker stop <id>`
- `permission denied ... docker.sock` na Linuxu: `sudo usermod -aG docker $USER`, potem se odjavi in prijavi
- `/health` javi napako: počakaj par sekund. Če ne pomaga, `docker compose down -v` (izbriše bazo)
- `git push` ne sprejme gesla: `gh auth login`
