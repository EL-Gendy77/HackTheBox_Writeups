1. The description of the challenge is shown below: ![](<Task1/1.png>)

2. First we open the challenge and we found this :![](<Task1/2.png>)

3. So we started  and we tried all options and found nothing: ![](<Task1/3.png>)

4. So we try to use burp and see the requests when we refresh the page and found this request to the API and found `/api/options` endpoint: ![](<Task1/4.png>)

5. we send the request to the repeater :![](<5.png>)

6. we found a secret option : ![](<6.png>)

7. we wrote the secret option in the challenge and the challenge is solved and the flag returned in the response: ![](<7.png>)

---
## What I learned ? 
```
- Inspecting API responses is an essential part of web reconnaissance.
- Burp Suite helps reveal what happens behind the interface.
- Secrets shouldn't be send to the client.
```
