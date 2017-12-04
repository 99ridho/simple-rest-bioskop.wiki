## List All Theaters

### Endpoint URL

```
GET /theaters
```

### Parameters

No parameters

### Response Example

```json
{
  "data": [
    {
      "id": 1,
      "name": "Bioskop Jaya",
      "address": "Jalan Malang",
      "description": "Bioskop Murah"
    },
    {
      "id": 2,
      "name": "Cinemaxxx",
      "address": "Malang Town Square",
      "description": "Bioskop Jaman Now"
    },
    {
      "id": 3,
      "name": "XXI",
      "address": "Malang Town Square",
      "description": "Bioskop Jaman Now"
    },
    {
      "id": 4,
      "name": "Dieng Bioskop",
      "address": "Jalan Dieng",
      "description": "Bioskop Jaman Now"
    }
  ]
}
```

## List All Movies

### Endpoint URL

```
GET /movies
```

### Parameters

No parameters

### Response Example

```json
{
  "data": [
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      }
    },
    {
      "id": 2,
      "theater_id": 2,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 2,
        "name": "Cinemaxxx",
        "address": "Malang Town Square",
        "description": "Bioskop Jaman Now"
      }
    },
    {
      "id": 3,
      "theater_id": 3,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 3,
        "name": "XXI",
        "address": "Malang Town Square",
        "description": "Bioskop Jaman Now"
      }
    },
    {
      "id": 4,
      "theater_id": 4,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 4,
        "name": "Dieng Bioskop",
        "address": "Jalan Dieng",
        "description": "Bioskop Jaman Now"
      }
    },
    {
      "id": 5,
      "theater_id": 4,
      "name": "Habibie Ainun",
      "synopsis": "Film Cinta",
      "duration": 220,
      "genre": "Love",
      "release_year": 2013,
      "theater_detail": {
        "id": 4,
        "name": "Dieng Bioskop",
        "address": "Jalan Dieng",
        "description": "Bioskop Jaman Now"
      }
    }
  ]
}
```

## List All Movies By Theater ID

### Endpoint URL

```
GET /theater/:theater_id/movies
```

### Parameters

```
:theater_id => theater id number
```

### Response Example

```json
{
  "data": [
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      }
    }
  ]
}
```

## List Upcoming Movie Schedule

### Endpoint URL

```
GET /movie/upcoming
```

### Parameters

No parameters

### Response Example

```json
{
  "data": [
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      },
      "play_date": "2018-01-20T17:45:00Z"
    },
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      },
      "play_date": "2018-01-20T10:39:00Z"
    }
  ]
}
```

## List Now Playing Movie Schedule

### Endpoint URL

```
GET /movie/now
```

### Parameters

No parameters

### Response Example

```json
{
  "data": [
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      },
      "play_date": "2018-01-20T17:45:00Z"
    },
    {
      "id": 1,
      "theater_id": 1,
      "name": "Keluarga Tak Kasat Mata",
      "synopsis": "Film Horor",
      "duration": 145,
      "genre": "Horror",
      "release_year": 2017,
      "theater_detail": {
        "id": 1,
        "name": "Bioskop Jaya",
        "address": "Jalan Malang",
        "description": "Bioskop Murah"
      },
      "play_date": "2018-01-20T10:39:00Z"
    }
  ]
}
```