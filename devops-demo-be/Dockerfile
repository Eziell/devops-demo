# Lightweight image we can work from
FROM python3.9-alpine as base
WORKDIR /app
COPY ./app 
RUN pip install -r requirements.txt

# Multi-stage deploy to ignore obsolete artifacts
FROM python3.9-alpine as deploy
COPY --from=base /app /app
EXPOSE 5000
CMD ["python", "app.py"]