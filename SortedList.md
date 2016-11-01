#SortedList Class
##Properties 
<table class="table table-bordered">
<tbody><tr>
<th style="width:25%;">Property</th>
<th>Description</th>
</tr>
<tr>
<td>Capacity</td>
<td>Gets or sets the capacity of the SortedList.</td>
</tr>
<tr>
<td>Count</td>
<td>Gets the number of elements contained in the SortedList.</td>
</tr>
<tr>
<td>IsFixedSize</td>
<td>Gets a value indicating whether the SortedList has a fixed size.</td>
</tr>
<tr>
<td>IsReadOnly</td>
<td>Gets a value indicating whether the SortedList is read-only.</td>
</tr>
<tr>
<td>Item</td>
<td>Gets and sets the value associated with a specific key in the SortedList.</td>
</tr>
<tr>
<td>Keys</td>
<td>Gets the keys in the SortedList.</td>
</tr>
<tr>
<td>Values</td>
<td>Gets the values in the SortedList.</td>
</tr>
</tbody></table>

##Methods

<table class="table table-bordered">
<tbody><tr>
<th style="width:5%;">Sr.No.</th>
<th>Methods</th>
</tr>
<tr>
<td>1</td>
<td>
<b>public virtual void Add(object key, object value);</b>
<p>Adds an element with the specified key and value into the SortedList.</p></td>
</tr>
<tr>
<td>2</td>
<td>
<b>public virtual void Clear();</b>
<p>Removes all elements from the SortedList.</p></td>
</tr>
<tr>
<td>3</td>
<td>
<b>public virtual bool ContainsKey(object key);</b>
<p>Determines whether the SortedList contains a specific key.</p></td>
</tr>
<tr>
<td>4</td>
<td>
<b>public virtual bool ContainsValue(object value);</b>
<p>Determines whether the SortedList contains a specific value.</p></td>
</tr>
<tr>
<td>5</td>
<td>
<b>public virtual object GetByIndex(int index);</b>
<p>Gets the value at the specified index of the SortedList.</p></td>
</tr>
<tr>
<td>6</td>
<td>
<b>public virtual object GetKey(int index);</b>
<p>Gets the key at the specified index of the SortedList.</p>
</td>
</tr>
<tr>
<td>7</td>
<td>
<b>public virtual IList GetKeyList();</b>
<p>Gets the keys in the SortedList.</p>
</td>
</tr>
<tr>
<td>8</td>
<td>
<b>public virtual IList GetValueList();</b>
<p>Gets the values in the SortedList.</p>
</td>
</tr>
<tr>
<td>9</td>
<td>
<b>public virtual int IndexOfKey(object key);</b>
<p>Returns the zero-based index of the specified key in the SortedList.</p>
</td>
</tr>
<tr>
<td>10</td>
<td>
<b>public virtual int IndexOfValue(object value);</b>
<p>Returns the zero-based index of the first occurrence of the specified value in the SortedList.</p>
</td>
</tr>
<tr>
<td>11</td>
<td>
<b>public virtual void Remove(object key);</b>
<p>Removes the element with the specified key from the SortedList.</p>
</td>
</tr>
<tr>
<td>12</td>
<td>
<b>public virtual void RemoveAt(int index);</b>
<p>Removes the element at the specified index of SortedList.</p>
</td>
</tr>
<tr>
<td>13</td>
<td>
<b>public virtual void TrimToSize();</b>
<p>Sets the capacity to the actual number of elements in the SortedList.</p></td>
</tr>
</tbody></table>
<h2>Example</h2>

