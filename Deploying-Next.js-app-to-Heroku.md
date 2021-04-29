At first, we have to deploy this app to Heroku manually.　  
　  
We don't have to set up this build pack if we use Next.js.　  
https://github.com/mars/create-react-app-buildpack　  
　  
I had to add the below codes to package.json.　  
{　  
  "scripts": {　  
    "dev": "next",　  
    "build": "next build",　  
    "start": "next start -p $PORT"　  
  }　  
}　  
Reference　    
https://github.com/mars/heroku-nextjs 　    
　    
We need to set up HEROKU_API_KEY and HEROKU_APP_NAME to GitHub settings.　  
You can check your HEROKU_API_KEY from this link.　  
https://dashboard.heroku.com/account　  
Reference　    
https://www.wantedly.com/companies/tutorial/post_articles/298834　  