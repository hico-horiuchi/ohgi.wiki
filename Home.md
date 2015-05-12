## Checklist

| NAMESPACE                    | METHOD   | IMPRIMENTATION |
|:-----------------------------|:---------|:---------------|
| `/aggregates`                | `GET`    |                |
| `/aggregates/:check`         | `GET`    |                |
| `/aggregates/:check`         | `DELETE` |                |
| `/aggregates/:check/:issued` | `GET`    |                |
| `/checks`                    | `GET`    | DONE           |
| `/checks/:check`             | `GET`    | DONE           |
| `/request`                   | `POST`   | DONE           |
| `/clients`                   | `GET`    | DONE           |
| `/clients`                   | `POST`   | -> `jit`       |
| `/clients/:client`           | `GET`    | DONE           |
| `/clients/:client`           | `DELETE` | DONE           |
| `/clients/:client/history`   | `GET`    | -> `history`   |
| `/events`                    | `GET`    | DONE           |
| `/events/:client`            | `GET`    | DONE           |
| `/events/:client/:check`     | `GET`    | DONE           |
| `/events/:client/:check`     | `DELETE` | DONE           |
| `/resolve`                   | `POST`   | DONE           |
| `/health`                    | `GET`    | DONE           |
| `/info`                      | `GET`    | DONE           |
| `/stashes`                   | `GET`    | -> `silence`   |
| `/stashes`                   | `POST`   | -> `silence`   |
| `/stashes/:path`             | `POST`   |                |
| `/stashes/:path`             | `GET`    |                |
| `/stashes/:path`             | `DELETE` | -> `silence`   |