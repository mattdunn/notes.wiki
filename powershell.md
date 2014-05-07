* how to print out all properties of an exception object in a catch block
<pre>
  try {
    ...
  }
  catch [Net.WebException] {
    $_ | fl * -Force
  }
</pre>