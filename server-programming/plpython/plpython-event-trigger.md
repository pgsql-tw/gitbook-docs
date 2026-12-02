<a id="PLPYTHON-EVENT-TRIGGER"></a>

# 44.6. 事件觸發程序函式 [#](#id-44.6.-event-trigger-functions) <a href="#id-44.6.-event-trigger-functions" id="id-44.6.-event-trigger-functions"></a>

<a id="id-1.8.11.14.2"></a>

PL/Python 可以用來定義事件觸發程序（另請參閱[第 38 章](../event-triggers/README.md "Chapter 38. Event Triggers")）。若要讓函式作為事件觸發程序被呼叫，PostgreSQL 規定該函式必須宣告為不接受任何引數，且回傳型別為 `event_trigger`。

當函式作為事件觸發程序使用時，字典 `TD` 會包含與觸發程序相關的值：

<dl class="variablelist"><dt><span class="term"><code class="varname">TD["event"]</code></span></dt><dd><p>
       引發此觸發程序的事件，以字串表示，例如
       <code class="literal">ddl_command_start</code>。
      </p></dd><dt><span class="term"><code class="varname">TD["tag"]</code></span></dt><dd><p>
       引發此觸發程序的指令標籤，以字串表示，例如
       <code class="literal">DROP TABLE</code>。
      </p></dd></dl>

[範例 44.1](https://www.postgresql.org/docs/19/plpython-event-trigger.html#PLPYTHON-EVENT-TRIGGER-EXAMPLE "Example 44.1. A PL/Python Event Trigger Function")展示了一個以 PL/Python 撰寫的事件觸發程序函式。

<a id="PLPYTHON-EVENT-TRIGGER-EXAMPLE"></a>

**範例 44.1. PL/Python 事件觸發程序函式**

這個範例觸發程序的作用很單純：每當執行受支援的指令時，就發出一則 `NOTICE` 訊息。

```

CREATE OR REPLACE FUNCTION pysnitch() RETURNS event_trigger
LANGUAGE plpython3u
AS $$
  plpy.notice("TD[event] => " + TD["event"] + " ; TD[tag] => " + TD["tag"]);
$$;

CREATE EVENT TRIGGER pysnitch ON ddl_command_start EXECUTE FUNCTION pysnitch();
```

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/plpython-event-trigger.html)（原文版本：19.0；核對日期：2026-12-02）
