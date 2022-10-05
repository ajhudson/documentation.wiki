# Techniques and Technologies

![image](https://user-images.githubusercontent.com/15981649/194057574-b8c799e4-ff85-4d59-8e1a-d1fd55745281.png)

Separate Runtime:completely independent with resources that don't share memory and no overlapping variables

Shared Runtime: work within same process and therefore share memory

---

The following types of micro\-frontends are going to scored based upon [Design Principles](evernote:///view/124434932/s650/4674b1ff-b166-65d1-1b98-5ef3be092c24/c9c63557-e90b-f23a-e9b2-62dbe261cf28/).

---

## Micro Apps

![image](https://user-images.githubusercontent.com/15981649/194057606-23420e6a-af64-4108-8e60-c136891ae9a3.png)

- You have apps on separate pages
- Shared components can be used for styles CSS
- Will need to be a single sign on mechanism to validate the same credentials so that when user is jumping between applications they don't have to be reauthenticated
- UX suffers because although there is an illusion at a unified application, there are limitations
    - e.g. On a shopping app, if I want to look in my basket, would be unusual to move away from product to show the basket

---

## IFrames

![image-2.png](image/image-2.png)

- The most obvious advantage is that there is the ability to have all applications on web page.
- Each app can be on any server
- UX suffers because it is diffucult to share resources with the base app, so you'd need a CDN
- UX is better than micro apps option because we can have several apps on the same page
- But UX suffers because of sizing issues you get with IFrames and you could end up with scrollbars appearing
- Performance might suffer because of separate runtimes
- Communication done from raising windows events or with backend microservices communicating with each other

---

## Web Components

![image](https://user-images.githubusercontent.com/15981649/194057633-2a991aee-72a0-42fe-a411-d05ba1c847fa.png)

Each app is rendered as a web component:

![image](https://user-images.githubusercontent.com/15981649/194057648-e76725b5-8171-49fe-b8a8-d137beec7942.png)

The advantages are that:

- Still provides encapsulation for each component
- Framework agnostic
- Series of W3C standards
    - Custom elements \(e.g. 
    - HTML templates
    - Shadow DOM
    - HTML imports
- Micro Frontends are custom elements
- Plenty of polyfills and support libraries for a consistent experience across browsers
- Browser as an API to raise events
- Web components score positively against all micro frontend principles
- Although one frontend could use React and another Angular, we need to be careful not to use too many due to shared runtime

---

## Framework Based Components

- Frameworks such as Angular / React / Vue cater for this
- Challenges
    - Vendor lock\-in
    - Web components preferred because they use web standards
    - Difficult to migrate
    - Difficult combining multiple frameworks
    - [https://single\-spa.surge.sh/](https://single-spa.surge.sh/)
- In terms of Micro Frontend Design Principles this falls short in:
    - Autonomous features
    - Tech agnostic

---

## Transclusion

There are types:

- Server\-side
- Client\-side

![image](https://user-images.githubusercontent.com/15981649/194057679-77c0ba9f-1215-4f6e-9957-c880ce91659d.png)

Application is rendered on the server\-side so the browser has no notion of micro\-frontend. Multiple apps are delivered as one page

This uses Edge side includes:

```
<html>
    <body>
        <include: appOne.com/index.html />
        <include: appTwo.com/index.html />
    </body>
</html>
```

Pros:

- Simplifies client side processing
- User experience is seamless

Cons:

- There could be performance issues on the "transclusion" server
- No native way of doing transclusion \(at least in 2018 when course was created\)

![image](https://user-images.githubusercontent.com/15981649/194057706-6fe094a7-6230-47c6-bf1c-32eb40bf0734.png)

For client side we can achieve transclusion by doing this with AJAX. There are still include tags:

```
<html>

    <body>

        <h-include: appOne.com/index.html /> 
        <h-include: appTwo.com/index.html /> 
    </body>

</html>
```

Pros: 

- No need for backend complexity

Cons:

- Makes frontend more complex
- Relies on 3rd party libraries for transclusion
- Performance can be hindered if different apps take longer to load than others

---

## Conclusion

Web components is the preferred option as meets all design principles
