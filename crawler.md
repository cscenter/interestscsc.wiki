## Loaders          
com.interestscsc.loaders -> 


```
#!java
public abstract class BaseLoader {
    public String loadData(String... argsToEncode) throws UnsupportedEncodingException, UnirestException {
        String url = getUrl();
        String[] encodedArgs = new String[argsToEncode.length];

        for (int i = 0; i < argsToEncode.length; i++) {
            encodedArgs[i] =  URLEncoder.encode(argsToEncode[i], "UTF-8");
        }

        HttpResponse<String> response = Unirest.get(String.format(url, encodedArgs))
                .header("Accept-Language", "ru-RU,ru;q=0.8,en-US;q=0.5,en;q=0.3")
                .asString();

        return response.getBody();
    }

    public abstract String getUrl();
}

public class TagPostLoader extends BaseLoader {

    @Override
    public String getUrl() {
        return "http://users.livejournal.com/%s/data/rss/?tag%s";
    }
}

public class UserInfoLoader extends BaseLoader {

    @Override
    public String getUrl() {
        return "http://users.livejournal.com/%s/data/foaf";
    }
}

public class UserTagsLoader extends BaseLoader {

    @Override
    public String getUrl() {
        return "http://users.livejournal.com/%s/tag/";
    }
}
```


## Parsers          
com.interestscsc.parsers -> 


```
#!java

public class PostParser {
private static final String POST_SELECTOR = "item";
    private static final String TITLE_SELECTOR = "title";
    private static final String TEXT_SELECTOR = "description";
    private static final String DATE_SELECTOR = "pubDate";
    private static final String URL_SELECTOR = "comments";
    private static final String TAG_SELECTOR = "category";
    private static final String COUNT_COMMENTS_SELECTOR = "lj:reply-count";

    public static List<Post> getPosts(String response, String user) {
        Document doc = Jsoup.parse(response);

        Elements selectionPosts = doc.select(POST_SELECTOR);

        List<Post> postList = new ArrayList<>();
        ...
    }
}

```