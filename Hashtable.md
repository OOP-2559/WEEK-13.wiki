#Hashtable Class
##Properties
<table class="table table-bordered">
<tbody><tr>
<th style="width:25%;">Property</th>
<th>Description</th>
</tr>
<tr>
<td>Count</td>
<td>Gets the number of key-and-value pairs contained in the Hashtable.</td>
</tr>
<tr>
<td>IsFixedSize</td>
<td>Gets a value indicating whether the Hashtable has a fixed size.</td>
</tr>
<tr>
<td>IsReadOnly</td>
<td>Gets a value indicating whether the Hashtable is read-only.</td>
</tr>
<tr>
<td>Item</td>
<td>Gets or sets the value associated with the specified key.</td>
</tr>
<tr>
<td>Keys</td>
<td>Gets an ICollection containing the keys in the Hashtable.</td>
</tr>
<tr>
<td>Values</td>
<td>Gets an ICollection containing the values in the Hashtable.</td>
</tr>
</tbody></table>


##Methods 
<table class="table table-bordered">
<tbody><tr>
<th style="width:5%;">Sr.No.</th>
<th>Method</th>
</tr>
<tr>
<td>1</td>
<td><b>public virtual void Add(object key, object value);</b>
<p>Adds an element with the specified key and value into the Hashtable.</p>
</td>
</tr>
<tr>
<td>2</td>
<td>
<b>public virtual void Clear();</b>
<p>Removes all elements from the Hashtable.</p></td>
</tr>
<tr>
<td>3</td>
<td>
<b>public virtual bool ContainsKey(object key);</b>
<p>Determines whether the Hashtable contains a specific key.</p>
</td>
</tr>
<tr>
<td>4</td>
<td><b>public virtual bool ContainsValue(object value);</b>
<p>Determines whether the Hashtable contains a specific value.</p>
</td>
</tr>
<tr>
<td>5</td>
<td>
<b>public virtual void Remove(object key);</b>
<p>Removes the element with the specified key from the Hashtable.</p>
</td>
</tr>
</tbody></table>
<h2>Example</h2>