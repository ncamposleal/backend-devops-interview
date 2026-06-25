## Developer experience

docker to create databases faster for local

docker run --name local-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
docker exec -it local-postgres psql -U postgres

## Performance 

list_posts and search_posts included a page and a limit size for results, it can't access to all memory all once. This pagination can be used in posts_by_tag too. 
get_post change .order_by("created_at") use inline query instead of order on result
get_post change queryset.update(view_count=F("view_count") + 1) to set inline query
create_post now filter on one query all the slug that exist, if a sended slug dont exist will be passed
find_user_by_email este metodo podria usar index en la tabla email
el metodo create_post podria usar redis para obtener los tag
Authentication using a JWT and a oauth validation for method create post, on this way we can use the author_id on cookie

## Production readiness

for cloud env is better use k8s file and use enviroment variables to connect databases
a health endpoint is needed to check status on server puede ser incluido en el archivo k8s