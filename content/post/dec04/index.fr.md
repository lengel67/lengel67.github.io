---
title: VHDL
description:
date: 2026-12-04
draft : false
slug: template041226
image:
categories:
    - Programmation
tags:
    - VHDL
weight: 1       
---

## Opérations

### Logiques

### Mathématiques

### Concaténation

### Changement de type

## Structures

### Entité

```VHDL
entity <entity_name> is
  generic (
    <generic_name> : <type> := <value>;
    <other generics>...
  );
  port (
    <port_name> : <mode> <type>;
    <other ports>...
  );
end <entity_name>;
```

### Architecture

```VHDL
```

### Process

```VHDL
```

### if

```VHDL
```

### case

```VHDL
case <expression> is
	when <constant_expression> =>
		-- Sequential Statement(s)
	when <constant_expression> =>
		-- Sequential Statement(s)
	when others =>
		-- Sequential Statement(s)
end case;

```

### With-Select

```VHDL
with <expression> select
	<target> <= <value> when <choices>,
  	<value> when <choices>,
  	<value> when <choices>,
  	...
  	<value> when others;
```

### When-Else

```VHDL
<target> <= <value> when <condition> else
  <value> when <condition> else
  <value> when <condition> else
  ...
  <value>;
```

## Librairie de composants en VHDL

### Portes logiques

Opérations de réduction

### Décodeurs

### Compteurs

### Multiplexeurs

### Registres
