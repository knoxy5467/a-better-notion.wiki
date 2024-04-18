# Prerequisites
Have docker installed and running.

Make sure that port 5432 and 8080 are unused.

# Run server and client

## Running with cargo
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

## Running with binaries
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

## Server Configuration
 - Edit the `hosts` array in Server.toml to set the IP / port. Recommended is: 
```
hosts = [
    ["127.0.0.1", 8080]
]
```
 - If running with cargo, Server.toml will be in the project root directory
 - If running with binaries, Server.toml will be in the same directory as the binaries