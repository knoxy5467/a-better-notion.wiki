Have docker installed and running.

Make sure that port 5432 and 8080 are unused.

Open terminal on your desired code editor and do the following:
Run Database: 
```
cd server/database
docker-compose up
```
Run Server: 
```
cargo run -p server
```
Run Client: 
```
cargo run -p client
```

aditionally you can build the client or server and utilize the executables:

```
cargo build --release
```
the executables will be located at `./target/release`

each of the executables require having a `Server.toml` in the same directory at execution, this is the settings file.
