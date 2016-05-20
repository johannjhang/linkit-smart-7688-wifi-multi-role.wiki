LinkIt Smart 7688 的 Wi-Fi 模式，預設只能 AP 與 station 擇一。

這樣子很不方便，因為一旦設定成 station 模式後，就沒辦法直接再透過 Wi-Fi AP 存取 7688，但設定成 AP 模式則又沒辦法透過 Wi-Fi station 存取網路。

雖然官方沒有開啟這個功能，不過其實 7688 的 Wi-Fi driver 是支援同時啟動這二個模式的。透過這個 repository 中提供的步驟，就可以達成囉！