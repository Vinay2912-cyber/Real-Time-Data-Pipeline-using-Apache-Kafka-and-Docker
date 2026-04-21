FROM python:3.9
WORKDIR /app
COPY . .
RUN pip install kafka-python pyspark
CMD ["python", "consumer.py"]