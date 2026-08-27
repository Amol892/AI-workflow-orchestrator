FROM python:3.14t-slim
WORKDIR /app
COPY pyproject.toml .
COPY src ./src
RUN pip install --no-cache-dir -e .
# Verify GIL is actually disabled in the built image before deploying:
#   docker run --rm <image> python -c "import sys; print(sys._is_gil_enabled())"
CMD ["python", "-m", "src.main"]
