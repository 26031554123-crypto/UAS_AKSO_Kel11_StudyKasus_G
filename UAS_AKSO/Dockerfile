FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY raid_sim.py .
ENV OUT_DIR=/app/output MPLBACKEND=Agg
CMD ["python", "raid_sim.py"]
