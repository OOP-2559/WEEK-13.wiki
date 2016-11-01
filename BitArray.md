#BitArray Class
##Properties 
<table class="table table-bordered">
<tbody><tr>
<th style="width:25%;">Property</th>
<th>Description</th>
</tr>
<tr>
<td>Count</td>
<td>Gets the number of elements contained in the BitArray.</td>
</tr>
<tr>
<td>IsReadOnly</td>
<td>Gets a value indicating whether the BitArray is read-only.</td>
</tr>
<tr>
<td>Item</td>
<td>Gets or sets the value of the bit at a specific position in the BitArray.</td>
</tr>
<tr>
<td>Length</td>
<td>Gets or sets the number of elements in the BitArray.</td>
</tr>
</tbody></table>
##Methods  


<table class="table table-bordered">
<tbody><tr><th style="width:5%;">Sr.No.</th>
<th>Methods</th>
</tr>
<tr>
<td>1</td>
<td><b>public BitArray And(BitArray value);</b>
<p>Performs the bitwise AND operation on the elements in the current BitArray against the corresponding elements in the specified BitArray.</p></td>
</tr>
<tr>
<td>2</td>
<td><b>public bool Get(int index);</b>
<p>Gets the value of the bit at a specific position in the BitArray.</p></td>
</tr>
<tr>
<td>3</td>
<td><b>public BitArray Not();</b>
<p>Inverts all the bit values in the current BitArray, so that elements set to true are changed to false, and elements set to false are changed to true.</p></td>
</tr>
<tr>
<td>4</td>
<td><b>public BitArray Or(BitArray value);</b>
<p>Performs the bitwise OR operation on the elements in the current BitArray against the corresponding elements in the specified BitArray.</p></td>
</tr>
<tr>
<td>5</td>
<td><b>public void Set(int index, bool value);</b>
<p>Sets the bit at a specific position in the BitArray to the specified value.</p></td>
</tr>
<tr>
<td>6</td>
<td><b>public void SetAll(bool value);</b>
<p>Sets all bits in the BitArray to the specified value.</p></td>
</tr>
<tr>
<td>7</td>
<td><b>public BitArray Xor(BitArray value);</b>
<p>Performs the bitwise eXclusive OR operation on the elements in the current BitArray against the corresponding elements in the specified BitArray.</p></td>
</tr>
</tbody></table>
 
