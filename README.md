# Joomla 6

Versions: Joomla 6.2.2 (PHP 8.5), MySQL 9.7.4 LTS, Adminer 6.3.2

    docker compose up -d

Because the `JOOMLA_ADMIN_*` variables are set, the site installs itself on first
boot — no web installer to click through.

- Site:  http://localhost:8082
- Admin: http://localhost:8082/administrator (`admin` / `AdminAdmin123!`)
- Adminer: http://localhost:8182

## Notes
- Joomla refuses admin passwords shorter than 12 characters; keep that in mind
  when editing `.env`.
- To use the interactive web installer instead, delete the `JOOMLA_SITE_NAME`
  through `JOOMLA_ADMIN_EMAIL` lines from `docker-compose.yml`.
- Reset everything: `docker compose down -v`
