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

Additionally, you can build the client or server and utilize the executables with

```
cargo build --release
```
The executables will be located at `./target/release`

Each of the executables require having a `Server.toml` in the same directory at execution, this is the settings file. This will automatically be created if it does not already exist - configure the server port/IP by editing Server.toml.

Run server:
```
cd ./target/release
./server
```

Run client:
```
# new terminal
cd ./target/release
./client
```
