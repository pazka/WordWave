# WordWave 

# Objective

This project is made for the artwork "Sonus Microform" directed by the artist Alessia Sanna. 
Multiple clients will display a data visualisation of the word spoken during a conference. 

Go watch in production : [https://wordwave.hosh.it/data.html](https://wordwave.hosh.it/data.html)

# Result 

## Behaviour

A unique client will register and manage a server. 
The server will broadcast all word modification to multiple clients which will display those words.

## Visualisation : 

?light => white background, black words

?min=N => won't display words which occur less than N times

![conférence](https://user-images.githubusercontent.com/8599093/159574811-6d00d700-837d-4f3f-ac5b-323d47cfb4d3.png)

## Admin interface : 

![image](https://user-images.githubusercontent.com/8599093/159574958-b7830c69-7c62-4d40-b575-9130d2910958.png)

 Recording / Not recording : 

![image](https://user-images.githubusercontent.com/8599093/159574985-8d5b1e44-8478-4ca1-b82b-3537f5e28e37.png)
![image](https://user-images.githubusercontent.com/8599093/159575004-59f309fb-8dc5-4ca5-a2ce-a5fea8479c65.png)

## Open Data : 
On the interface or at urls : 
```
words/current/recorded -> Logs of recorded words
words/current/registered -> Logs or counted words
words/current/count -> total count
words/current/meta -> meta informations
words/current/stop -> excluded word
words/current -> meta + count
```

# Build your own

The image is built by the root `Dockerfile` (two Node build stages for the fronts, a Python runtime for
`COMServer/`). Requirements: docker.

```sh
docker build -t wordwave .
```

How to test it: [TESTING.md](TESTING.md). How it runs on the hosh.it box (hardened compose, env vars,
releases): [DEPLOY.md](DEPLOY.md) and `docker-compose.example.yml`. The server refuses to start without
`LOGIN`, `MDP` and `SECRET` (see `.env.example`); there are no default credentials.

# WIP
    
### TODO : 

- Gradual culling of weak words (7/8 culled for 7000 registered and 2500 counted) 
- Gradual center + darken + Smallest when comming to certain number of words
- Clean up Render function to incroporate those function in a clean anner
- Plural test (remove -s)

- Sonus Microform keeps screen on wake up = 1h 
- Test voice register when screen is hidden = 1h

- Optimize WordWaveWeb for better perf (P5.js / WebGL / Unity) = 3h
