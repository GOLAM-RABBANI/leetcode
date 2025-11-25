414. Third Maximum Number
Solved
Easy
Topics
premium lock icon
Companies
Given an integer array nums, return the third distinct maximum number in this array. If the third maximum does not exist, return the maximum number.


Example 1:

Input: nums = [3,2,1]
Output: 1
Explanation:
The first distinct maximum is 3.
The second distinct maximum is 2.
The third distinct maximum is 1.
Example 2:

Input: nums = [1,2]
Output: 2
Explanation:
The first distinct maximum is 2.
The second distinct maximum is 1.
The third distinct maximum does not exist, so the maximum (2) is returned instead.
Example 3:

Input: nums = [2,2,3,1]
Output: 1
Explanation:
The first distinct maximum is 3.
The second distinct maximum is 2 (both 2's are counted together since they have the same value).
The third distinct maximum is 1.
 

## Solution in JavaScript

var thirdMax = function(nums) {
     let sortedNumber = nums.sort((a,b)=>b-a);
    let unique = [...new Set(sortedNumber)];
    let total = unique.length;
    
  if(total>2){
      return unique[2];
  }else{
      return unique[0];
  }
};
 

## Solution in PHP
class Solution {

   public function thirdMax($nums) {
        $unique = array_unique($nums);
        rsort($unique);//not rearrange the index number
        $total = count($unique);
    
        if($total>2){
            return $unique[2];
        }else{
            return $unique[0];
        }
   }
}

## Solution in RUST
impl Solution {
    pub fn third_max(nums: Vec<i32>) -> i32 {
         let mut unique: Vec<i32> = nums.into_iter().collect::<std::collections::HashSet<_>>()
        .into_iter()
        .collect();
    
        unique.sort_by(|a, b| b.cmp(a));
        
        let total = unique.len();
        
        if total > 2 {
            return unique[2]; 
        } else {
            return unique[0];  
        }
    }
}