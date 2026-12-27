# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 2 組：free5GC 主備高可用性實驗與設計取捨）

當 free5GC 的網路功能發生故障時，已連線的使用者裝置（UE）能否繼續傳送資料，並完成後續信令交換？我們在單節點 Kubernetes 上為 AMF、SMF 與 UPF 實作主備接手，並以 UERANSIM 驗證既有連線。多 UE 重測涵蓋 5、10、20 台裝置，每種規模各一輪，六次 AMF 或 SMF 容器故障後的接手均通過。[實驗結果與限制](https://github.com/ki225/free5gc-ab-ha/blob/87ed74b0e8f15b0e8c9faab522992c3d83846abb/ha/final/README.md)
