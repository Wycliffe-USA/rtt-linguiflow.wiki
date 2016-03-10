1. Navigate to `localhost:5984/_utils/`     
1. Click on `alignments`    
1. Select one of the data documents    
1. Verify that there are 4 fields: `_id`, `_rev`, `maps`, and `src`. The first two fields should contain hexadecimal hashes; the `src` field should contain a single word; and the `maps` field should contain a list of paired words and numbers     
1. Navigate back to `alignments`     
1. In the top right hand corner, click on the dropdown `View` menu and select `alignments_by_srcWord`    
1. Verify that this produces a series of key-value pairs that have a string as the key and a list of paired strings and numbers as the value    
1. Go to [Step 6]