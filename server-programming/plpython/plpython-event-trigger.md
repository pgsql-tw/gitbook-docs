<a id="PLPYTHON-EVENT-TRIGGER"></a>

# 44.6. Event Trigger Functions [#](#id-44.6.-event-trigger-functions)

<a id="id-1.8.11.14.2"></a>

PL/Python can be used to define event triggers
(see also [Chapter 38](../event-triggers/README.md "Chapter 38. Event Triggers")).
PostgreSQL requires that a function that is to
be called as an event trigger must be declared as a function with no
arguments and a return type of `event_trigger`.

When a function is used as an event trigger, the dictionary
`TD` contains trigger-related values:

<dl class="variablelist"><dt><span class="term"><code class="varname">TD["event"]</code></span></dt><dd><p>
       The event the trigger was fired for, as a string, for example
       <code class="literal">ddl_command_start</code>.
      </p></dd><dt><span class="term"><code class="varname">TD["tag"]</code></span></dt><dd><p>
       The command tag for which the trigger was fired, as a string, for
       example <code class="literal">DROP TABLE</code>.
      </p></dd></dl>

[Example 44.1](https://www.postgresql.org/docs/19/plpython-event-trigger.html#PLPYTHON-EVENT-TRIGGER-EXAMPLE "Example 44.1. A PL/Python Event Trigger Function") shows an example of an
event trigger function in PL/Python.

<a id="PLPYTHON-EVENT-TRIGGER-EXAMPLE"></a>

**Example 44.1. A PL/Python Event Trigger Function**

This example trigger simply raises a `NOTICE` message
each time a supported command is executed.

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

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/plpython-event-trigger.html)（英文原文，待翻譯；擷取日期：2026-12-01）
