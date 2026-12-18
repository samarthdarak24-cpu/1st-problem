FROM node:20-slim AS web
WORKDIR /web
COPY web/package*.json ./
RUN npm install --no-audit --no-fund
COPY web/ ./
RUN npm run build

FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY python/ ./python/
COPY app.py ./
COPY --from=web /web/dist ./web-static
ENV PORT=8000
EXPOSE 8000
CMD ["python", "app.py"]
