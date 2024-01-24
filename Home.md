Welcome to the Javascript_interview_questions wiki!
````
/* 1.Palindrome Checker: Write a function to check if a given string is a palindrome.?
function get_poliindrome(str){
    
    const clean_str = str.replace(/[^A-Ba-z0-9]/,"").toLowerCase()
    
    const reverse_str = str.split('').reverse().join('')

    
    return str===reverse_str
}

const str = "madam"
const result = get_poliindrome(str);
console.log(result)  */``
