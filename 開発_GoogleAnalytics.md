# トラッキングコード
* トラッキングするすべてのウェブページの <HEAD> 内の最初の要素として貼り付けてください。
```
<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-148798721-1"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'UA-148798721-1');
</script>
```