---
title: {{ replace .Name "-" " " | title | printf "%q" }}
date: {{ .Date }}
slug: {{ .Name | urlize | printf "%q" }}
type: post
draft: true
# categories: []
# tags: []
---

<!--more-->
