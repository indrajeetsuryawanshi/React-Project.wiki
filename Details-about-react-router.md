
React Router=>

             It is fully-featured client and server-side routing library for React
             Helps create and navigate between different urls that make up your web applictaion
             Provides unique urls for different components in the app and makes the ui easily shareable with others users.

   -React router is to coonect the url in the browser with our  react applictaion for that raect router provides a component called browser router with which we need to wrap our entire app .

   Link-component=> the link components renders an anchor element in the dom.
nav Link-component=> which knows whether or not  it is the active link use this component to style the active ink in nav bar.

   useNavigate=> when i click the button navigate to the order-summary page to navigate programmitacally reactrouter provides the use navigate(jana,chalana, marg  nirdeshan karna,rasta dhikhana ya batana) hook.
     this hook returns a function which we are going to call as navigate 
     back button also navigateby usin usenavigate hook 

    NavLink=> is a special kind of <Link> that knows whether or not it is "active". T 

  {replace:true} by using this optional property we direct back to the browser without back history   

  Nested routes=>
                Nested Routes are a powerful feature. While most people think React Router only routes a user from page to page, it also allows one to exchange specific fragments of the view based on the current route. For example, on a user page one gets presented multiple tabs (e.g. Profile, Account) to navigate through a user's information. By clicking these tabs, the URL in the browser will change, but instead of replacing the whole page, only the content of the tab gets replaced.
                

  Outlet=> the products page still does not know where to render the child component for that outlet componentis used. (in nested route) 

  Index Route =>A route that shares the same URL as the parent route but renders as the default child route inside of <Outlet>.   (by dault we need which route for that we need index route) 
  (when we want to be rendered at the parent url make use of an index route)   

  Dynamic Routes=>    
  useParams hook=>
                extract the route parameter we need this hook.
                this hooks return object of key value pair and call its params

  useSearchparams hook =>
                        when click on the active users or reset filter button we need to add or remove  the search param to deal with serach param react router provides a hook called use search params.
                        this hook return two value 1st one is an object 2nd value is function .
                        it is very similar to usestate hook.

  Relative Links => relative links does not start with forward slash .
  Lazy laod routes=>
                    lazy loading is a technique where compoenents not required in the homepage can be split into separate code bundles and downloaded only when the user navigates to that page .
                    it helps reduce initial load time  thereby improving performance .

                    lazy is function that take another function as argument  that argument called dynamic import

Authentication=>react context => when we need to protect some route in the app from users who not loggedin .
                we protect route using react router  and context api from react   .
                profile route should be protected and accessible only if the user is logged in so for that we need a functionality is to user is login or not for that we maintain a user state variable and provide it in the entire componenet tree usin react context                   