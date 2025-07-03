# This page is being prepared...

ReCodEx is an open-source system for automated evaluation of coding assignments. It is being developed at [School of Computer Science](https://cs.mff.cuni.cz), [Faculty of Mathematics and Physics](https://www.mff.cuni.cz), [Charles University](https://cuni.cz) in Prague (Czechia). Its main objective is to assist with practical coding classes, evaluating lab assignments, homework, and lab tests.

![logo](https://github.com/user-attachments/assets/62009d17-80c6-4f57-b510-fcd84a0f1dd0)

ReCodEx is implemented as a distributed application with a web interface. Its [core module](https://github.com/ReCodEx/api) implements business logic, manages data, coordinates submission evaluation, handles security, and exposes a REST API for both the client and all other modules. The [web client](https://github.com/ReCodEx/web-app) is a single-page application implemented in React. An additional [CLI application](https://github.com/ReCodEx/cli) is provided to simplify scripting. Communication between the core module and [backend workers](https://github.com/ReCodEx/worker) (which are responsible for evaluating the submissions) is handled by [a ZeroMQ broker](https://github.com/ReCodEx/broker), which is also responsible for queuing the evaluation jobs. To provide a direct connection between the broker and web clients, a separate [Monitor](https://github.com/ReCodEx/monitor) module is associated with the broker, providing a WebSocket API for progress reporting (so the UI can visualize the evaluation in real-time). The data are stored in a MySQL database, except for the files (submissions, testing data, ...), which are stored on the file system.


## Course organization


