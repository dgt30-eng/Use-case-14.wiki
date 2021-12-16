These *endpoints* are use case methods that have the objective of creating, obtaining information or deleting an upload and download zone.

#### Create loading and unloading zone

- Method: POST

- URL: {baseUrl}/v1/area

- Body:
  
  ```json
  {
      "municipalityIneCode":50297,
      "loadingAreaId":2,
      "address":"abc",
      "postalCode":1,
      "timetable":"abc",
      "capacity":0,
      "geoJsonAddress":{
          "type":"Polygon",
          "coordinates":[
              [
                  [-0.864299,41.646176],[-0.864162,41.646250], 
                  [-0.864135,41.646412],[-0.864408,41.646432], 
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
          ]
      }
  }
  ```

#### Obtain information on the loading and unloading areas of a municipality

- Method: GET

- URL: {baseUrl}/v1/area/{municipalityIneCode}

- Response:
  
  ```json
  [
      {
          "municipalityIneCode": 50297,
          "loadingAreaId": "1",
          "postalCode": 1,
          "address": "abcdef",
          "timetable": "newTimeTable",
          "capacity": 0,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates": [
              [
                  [-0.864299,41.646176],[-0.864162,41.646250], 
                  [-0.864135,41.646412],[-0.864408,41.646432], 
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
            ]
          }
      },
      {
          "municipalityIneCode": 50297,
          "loadingAreaId": "2",
          "postalCode": 1,
          "address": "abcdefg",
          "timetable": "abc",
          "capacity": 10,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates": [
              [
                  [-0.864299,41.646176],[-0.864162,41.646250], 
                  [-0.864135,41.646412],[-0.864408,41.646432], 
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
            ]
          }
      }
  ]
  ```

#### Obtain information about a loading and unloading area

- Method: GET

- URL: {baseUrl}/v1/area/{municipalityIneCode}/{loadingAreaId}

- Response:
  
  ```json
  [
      {
          "municipalityIneCode": 50297,
          "loadingAreaId": "1",
          "postalCode": 1,
          "address": "abcdef",
          "timetable": "newTimeTable",
          "capacity": 0,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates": [
              [
                  [-0.864299,41.646176],[-0.864162,41.646250], 
                  [-0.864135,41.646412],[-0.864408,41.646432], 
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
            ]
          }
      }
  ]
  ```

#### Delete loading and unloading area

- Method: DEL

- URL: {baseUrl}/v1/area/{municipalityIneCode}/{loadingAreaId}
