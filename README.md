# GPU K8s Lab

Лаба по Kubernetes + GPU: сравнение режимов exclusive / time-slicing / MPS на Tesla T4.

## Окружение
- VM: 8 vCPU, 31 ГБ RAM, Ubuntu 22.04.5
- GPU: NVIDIA Tesla T4 (15 ГБ)
- Kubernetes 1.34.8, containerd, Flannel
- GPU Operator v25.10.1, драйвер 580.105.08
- Мониторинг: kube-prometheus-stack + DCGM Exporter
- Workload: BERT-base, PyTorch 2.5.1

## Файлы
- `manifests/` — Job с BERT, ConfigMap с профилями шаринга, ServiceMonitor для DCGM
- `logs/` — логи прогонов
- `screenshots/` — Grafana и графики nvidia-smi
- `data/` — сырые замеры nvidia-smi
- `report/` — отчёт .docx

## Результаты

| Режим | Pod | Время job | Util | Память |
|---|---|---|---|---|
| Exclusive | 1 | 151 с | 99% | 2448 MiB |
| Time-slicing | 3+1 | 487 с | 100% | 7341 MiB |
| MPS | 3+1 | 600 с | 100% | 7165 MiB |

Exclusive в 3-4× быстрее. MPS медленнее time-slicing — BERT и так грузит GPU на 100%, MPS добавляет конкуренцию процессов. Параллельно поместились только 3 job из 4 (упёрлись в CPU/RAM узла).

## Переключение режимов

```
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')

# exclusive
kubectl label node $NODE nvidia.com/device-plugin.config-

# time-slicing
kubectl label node $NODE nvidia.com/device-plugin.config=t4-timeslicing-4 --overwrite

# MPS
kubectl label node $NODE nvidia.com/device-plugin.config=t4-mps-4 --overwrite

kubectl rollout restart -n gpu-operator daemonset/nvidia-device-plugin-daemonset
kubectl apply -f manifests/bert-ml-task.json
```
