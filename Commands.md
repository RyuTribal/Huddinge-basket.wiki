Developer Command Prompt

Start server: ng serve --open

Push: git add -A -> git commit -m "comment" -> git push origin BRANCH

Pull: git pull origin BRANCH

Make new page: ng create component "name of page" -> gå in på app-routing.module.ts och lägg till under const routes: Routes och importera nya sidans component från app.module.ts till app.routing.module.ts