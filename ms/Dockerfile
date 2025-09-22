FROM ubuntu
WORKDIR /app
RUN apt-get update && apt-get install -y default-jre
COPY *.class .
CMD ["java","HelloWorld"]
