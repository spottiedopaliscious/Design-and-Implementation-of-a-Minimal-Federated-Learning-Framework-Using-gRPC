# This Dockerfile builds the image that runs the coordinator in its own
# container. It starts with a slim Python image, copies the coordinator code
# contract, and dependencies. During the build
# grpc_tools.protoc generates the Python message classes and gRPC bindings in
# the app directory. When the container starts, it runs coordinator.py, which
# starts the gRPC server on port 50051 by default.
# docker compose exec coordinator ls /app
# federated_learning_pb2.py : Generated Python classes for the messages in the contract, such as StartTrainingRequest and JobStatus. These classes can turn a message into bytes and reconstruct it from bytes
# federated_learning_pb2_grpc.py: Generated Python code for the RPCs in the contract. It gives the CLI a CoordinatorServiceStub for making calls and gives the server a registration function for connecting those calls to the coordinator’s methods.
# Take StartTraining. The CLI uses a class from pb2.py to build the request with a job ID. It uses the stub from pb2_grpc.py to send that request. On the server, gRPC uses the generated registration to route it to StartTraining in coordinator.py, where the job is actually started. That’s the lecture’s distinction between marshalling the message and calling the server procedure.
# docker compose exec coordinator cat /app/federated_learning_pb2.py
# docker compose exec coordinator cat /app/federated_learning_pb2_grpc.py

FROM python:3.14-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
COPY contracts/ contracts/
COPY distributed/coordinator/coordinator.py distributed/coordinator/state.py ./
RUN pip install --no-cache-dir -r requirements.txt \
    && python -m grpc_tools.protoc -I contracts --python_out=. --grpc_python_out=. contracts/federated_learning.proto
EXPOSE 50051
STOPSIGNAL SIGINT
ENTRYPOINT ["python", "coordinator.py"]
