# 54.1.5. 協定擴充

<a id="PROTOCOL-EXTENSIONS"></a>

## 54.1.5. 協定擴充 [#](#protocol-extensions) <a href="#protocol-extensions" id="protocol-extensions"></a>

伺服器與用戶端還可以針對所使用的協定版本，另外協商個別的協定擴充。這些擴充由用戶端在啟動訊息中提出，形式是帶有 `_pq_.` 前綴的特殊名稱參數。伺服器會傳送一則列出被拒絕參數名稱的 NegotiateProtocolVersion 訊息，藉此拒絕任何未知或不受支援的擴充；此時用戶端可以自行決定是否繼續連線。[表 54.3](#protocol-extensions-table) 與[表 54.4](#reserved-protocol-extensions-table) 分別記載支援的與保留的協定擴充參數。

<a id="PROTOCOL-EXTENSIONS-TABLE"></a>

### 表 54.3. 支援的協定擴充 [#](#protocol-extensions-table) <a href="#protocol-extensions-table" id="protocol-extensions-table"></a>

<table border="1" class="table" summary="支援的協定擴充"><colgroup><col/><col/><col/><col class="last"/></colgroup><thead><tr><th>參數名稱</th><th>值</th><th>支援版本</th><th>說明</th></tr></thead><tbody><tr><td class="auto-generated"> </td><td class="auto-generated"> </td><td class="auto-generated"> </td><td align="center" valign="middle">
        <span class="emphasis"><em>（目前尚未定義任何支援的協定擴充。）</em></span>
       </td></tr></tbody></table>

<a id="RESERVED-PROTOCOL-EXTENSIONS-TABLE"></a>

### 表 54.4. 保留的協定擴充 [#](#reserved-protocol-extensions-table) <a href="#reserved-protocol-extensions-table" id="reserved-protocol-extensions-table"></a>

<table border="1" class="table" summary="保留的協定擴充"><colgroup><col/><col/></colgroup><thead><tr><th>參數名稱</th><th>說明</th></tr></thead><tbody><tr><td><code class="literal">_pq_.<em class="replaceable"><code>[name]</code></em></code></td><td>其他任何以 <code class="literal">_pq_.</code> 開頭、且未在上方定義的參數名稱，都保留供未來的協定擴充使用。伺服器<span class="emphasis"><em>必須</em></span>在<a class="link" href="../protocol-flow.md#protocol-flow-start-up">啟動流程</a>中傳送 NegotiateProtocolVersion 訊息，拒絕從用戶端收到的任何此類參數，除此之外應繼續連線。
      </td></tr><tr><td><code class="literal">_pq_.test_protocol_negotiation</code></td><td>保留供協定 greasing 使用。libpq 可能會傳送此擴充，以測試伺服器與中介軟體是否正確實作協定擴充協商。伺服器<span class="emphasis"><em>不得</em></span>為此參數加入特殊處理邏輯；只應透過 NegotiateProtocolVersion 訊息送出所有不受支援選項（包括此選項）的清單。
      </td></tr></tbody></table>

<br>

[返回 54.1. 概觀](../protocol-overview.md#protocol-overview)

[回到 54.1. 概觀](../protocol-overview.md#protocol-overview)

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/protocol-overview.html)（原文版本：19.0；核對日期：2026-12-04）
