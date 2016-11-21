# TCP data channel

## Master

Before we start master we have to set up some of environment variables:
* `RANK` (needs to be set to 0)
* `WORLD_SIZE` (number of processes in network: 1 + #workers)
* `MASTER_PORT` (port on which master will listen to incoming connections)


## Worker

Worker needs little different set of environment variables:
* `RANK`
* `MASTER_ADDR` ("ip:port" or "host:port")


## Example (one hosts)

It is important to say that this example is **NOT** proper way of using TCP backend because workers will race to acquire port and socket to listen.

Example program spawns 3 threads: master and 2 workers.

```c++
#include "<path_to>/DataChannelTCP.hpp"

#include <iostream>
#include <thread>
#include <vector>

std::vector<std::thread> g_all_workers;
std::mutex g_mutex;

void master() {
  g_mutex.lock();
  setenv("WORLD_SIZE", "3", 1);
  setenv("RANK", "0", 1);
  setenv("MASTER_PORT", "45678", 1);
  auto masterChannel = std::make_shared<thd::DataChannelTCP>(); // reads all env variable
  g_mutex.unlock();

  masterChannel->init();
  std::cout << "master" << std::endl;

  // wait for all workers to finish
  for (auto& worker : g_all_workers) {
    worker.join();
  }
}

void worker(int id) {
  g_mutex.lock();
  setenv("RANK", std::to_string(id).data(), 1);
  setenv("MASTER_ADDR", "127.0.0.1:45678", 1);
  auto workerChannel = std::make_shared<thd::DataChannelTCP>(); // reads all env variable
  g_mutex.unlock();

  /*
   * Wait for other processes to initialize.
   * It is to avoid race in acquiring socket and port for listening (in init function).
   */
  std::this_thread::sleep_for(std::chrono::milliseconds(400 * workerChannel->getRank()));
  workerChannel->init();
  std::cout << "worker: " << workerChannel->getRank() << std::endl;
}

int main() {
  // start master
  std::thread master_thread(master);

  // start workers
  for (int id = 1; id <= 2; ++id) {
    g_all_workers.push_back(std::thread(worker, id));
  }

  master_thread.join();
  return 0;
}
```
<br>
To start it we need to type:
```bash
./<compiled_program_name>
```
<br>
## Example (multiple hosts)

If you setup all environment variables on all hosts you can compile and run this simple program on each of them.

```c++
#include "<path_to>/DataChannelTCP.hpp"
#include <iostream>

int main(int argc, char **argv) {
  auto dataChannel = std::make_shared<thd::DataChannelTCP>();
  dataChannel->init();

  if (dataChannel->getRank() == 0) {
    std::cout << "master" << std::endl;
  } else {
    std::cout << "worker: " << dataChannel->getRank() << std::endl;
  }

  return 0;
}
```
<br>
To start it we need to type on each host:
```bash
./<compiled_program_name>
```
<br>

# MPI data channel

## Example

Here is simple program which starts master and 2 workers.

```c++
#include "<path_to>/DataChannelMPI.hpp"
#include <iostream>

int main(int argc, char **argv) {
  auto dataChannel = std::make_shared<thd::DataChannelMPI>();
  dataChannel->init();

  if (dataChannel->getRank() == 0) {
    std::cout << "master" << std::endl;
  } else {
    std::cout << "worker: " << dataChannel->getRank() << std::endl;
  }

  return 0;
}
```
<br>
To start it we need to type:
```bash
mpirun -n 3 <compiled_program_name>
```