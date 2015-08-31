## Checklist

| NAMESPACE                    | METHOD   | IMPRIMENTATION |
|:-----------------------------|:---------|:---------------|
| `/clients`                   | `GET`    | DONE           |
| `/clients`                   | `POST`   | -> `jit`       |
| `/clients/:client`           | `GET`    | DONE           |
| `/clients/:client`           | `DELETE` | DONE           |
| `/clients/:client/history`   | `GET`    | -> `history`   |
| `/checks`                    | `GET`    | DONE           |
| `/checks/:check`             | `GET`    | DONE           |
| `/request`                   | `POST`   | DONE           |
| `/events`                    | `GET`    | DONE           |
| `/events/:client`            | `GET`    | DONE           |
| `/events/:client/:check`     | `GET`    | DONE           |
| `/events/:client/:check`     | `DELETE` | DONE           |
| `/resolve`                   | `POST`   | DONE           |
| `/results`                   | `GET`    | DONE           |
| `/results/:client`           | `GET`    | DONE           |
| `/results/:client/:check`    | `GET`    | DONE           |
| `/aggregates`                | `GET`    | DONE           |
| `/aggregates/:check`         | `GET`    | DONE           |
| `/aggregates/:check`         | `DELETE` | DONE           |
| `/aggregates/:check/:issued` | `GET`    | DONE           |
| `/stashes`                   | `GET`    | -> `silence`   |
| `/stashes`                   | `POST`   | -> `silence`   |
| `/stashes/:path`             | `POST`   |                |
| `/stashes/:path`             | `GET`    |                |
| `/stashes/:path`             | `DELETE` | -> `silence`   |
| `/health`                    | `GET`    | DONE           |
| `/info`                      | `GET`    | DONE           |