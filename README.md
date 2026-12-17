# ICCAD2024_benchmarks-part2（ICCAD 2024 CAD Contest 測資，第 2／2 個）

[ICCAD 2024 CAD Contest](https://www.iccad-contest.org/2024/Problems.html) Problem C（Scalable Logic Gate Sizing Using ML Techniques and GPU Acceleration）hidden case 的 CircuitOps IR tables。其餘所有內容（A、B 兩題、C 題文件、netlist／DEF、公開設計的 IR tables）和完整說明在 [part1](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part1)。

| Repo | 內容 |
|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part1) | Problem A、B 全部；Problem C 其餘全部 |
| [part2](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part2)（這個） | Problem C `IR_Tables/hidden1`～`hidden5`（281 MB） |

2026-12-17 下載，內容沒有修改。

## 來源

出題方官方 GitHub [ASU-VDA-Lab/2024_ICCAD_Contest_Gate_Sizing_Benchmark](https://github.com/ASU-VDA-Lab/2024_ICCAD_Contest_Gate_Sizing_Benchmark)（commit `2037507`，2024-11-07）的 `IR_Tables/hidden1`～`hidden5`，原樣複製，路徑和 part1 一致，把兩個 repo 疊在一起就是出題方 repo 的完整內容（submodule 除外）。官網把這個 GitHub 列為 Problem C 的「Hidden Case」來源。

每個資料夾有 9 個 `.csv.bz2`：`cell_cell_edge`、`cell_net_edge`、`cell_pin_edge`、`cell_properties`、`libcell_properties`、`net_pin_edge`、`net_properties`、`pin_pin_edge`、`pin_properties`。對應的 netlist、DEF、SDC 和參考解在 part1 的 `design/hidden1`～`hidden5`。

## 授權

出題方 GitHub 沒有 LICENSE 檔。

## 其他檔案

- `SHA256SUMS`：這個 repo 每個檔案的 SHA-256，用 `sha256sum -c SHA256SUMS` 核對。
