## Checklist

| NAMESPACE                    | METHOD   | CHECK |
|:-----------------------------|:---------|:------|
| `/aggregates`                | `GET`    |       |
| `/aggregates/:check`         | `GET`    |       |
| `/aggregates/:check`         | `DELETE` |       |
| `/aggregates/:check/:issued` | `GET`    |       |
| `/checks`                    | `GET`    | OK!   |
| `/checks/:check`             | `GET`    | OK!   |
| `/request`                   | `POST`   | OK!   |
| `/clients`                   | `GET`    | OK!   |
| `/clients/:client`           | `GET`    | OK!   |
| `/clients/:client`           | `DELETE` | OK!   |
| `/clients/:client/history`   | `GET`    | OK!   |
| `/events`                    | `GET`    | OK!   |
| `/events/:client`            | `GET`    | OK!   |
| `/events/:client/:check`     | `GET`    | OK!   |
| `/events/:client/:check`     | `DELETE` | OK!   |
| `/resolve`                   | `POST`   | OK!   |
| `/health`                    | `GET`    | OK!   |
| `/info`                      | `GET`    | OK!   |
| `/stashes`                   | `GET`    |       |
| `/stashes`                   | `POST`   |       |
| `/stashes/:path`             | `POST`   |       |
| `/stashes/:path`             | `GET`    |       |
| `/stashes/:path`             | `DELETE` |       |
