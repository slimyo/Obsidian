
ssh -N -L 0.0.0.0:30000:127.0.0.1:30000 c220@10.192.43.66

curl.exe -s http://127.0.0.1:30000/v1/models

open-webui serve # 默认 http://localhost:8080

**URL**：`http://localhost:30000/v1`

http://localhost:8080