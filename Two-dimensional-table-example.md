```cs
List<int> numbers = new List<int>() { 1, 2, 3, 4, 6, 7, 8, 9, 10 };
...
Table(Attrs("#table-example"),
    Tbody(
        Each(numbers, (i) => Tr(
            Each(numbers, (j) => Td(
                (i * j).ToString()
            ))
        ))
    )
)
```

The code above will generate this table:
<table id="table-example"><tbody><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>2</td><td>4</td><td>6</td><td>8</td><td>12</td><td>14</td><td>16</td><td>18</td><td>20</td></tr><tr><td>3</td><td>6</td><td>9</td><td>12</td><td>18</td><td>21</td><td>24</td><td>27</td><td>30</td></tr><tr><td>4</td><td>8</td><td>12</td><td>16</td><td>24</td><td>28</td><td>32</td><td>36</td><td>40</td></tr><tr><td>6</td><td>12</td><td>18</td><td>24</td><td>36</td><td>42</td><td>48</td><td>54</td><td>60</td></tr><tr><td>7</td><td>14</td><td>21</td><td>28</td><td>42</td><td>49</td><td>56</td><td>63</td><td>70</td></tr><tr><td>8</td><td>16</td><td>24</td><td>32</td><td>48</td><td>56</td><td>64</td><td>72</td><td>80</td></tr><tr><td>9</td><td>18</td><td>27</td><td>36</td><td>54</td><td>63</td><td>72</td><td>81</td><td>90</td></tr><tr><td>10</td><td>20</td><td>30</td><td>40</td><td>60</td><td>70</td><td>80</td><td>90</td><td>100</td></tr></tbody></table>