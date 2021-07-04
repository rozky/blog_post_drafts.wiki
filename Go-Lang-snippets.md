# Go lang snippets

## Regex

### Regexp with groups

```go
type RestUrlString string
func (s RestUrlString) Server() Server {
	var pattern = regexp.MustCompile(`^(http|https)://(.*):(\d{4,5})$`)
	if !pattern.MatchString(string(s)) {
		panic(fmt.Sprintf("<schema>://<host>:<port> format expected but got %s", s))
	}

	groups := pattern.FindStringSubmatch(string(s))

	port, err := strconv.Atoi(groups[3])
	if err != nil {
		panic(fmt.Sprintf("<schema>://<host>:<port> format expected but got %s, error=%s", s, err))
	}

	return Server{
		Schema: groups[1],
		Host: groups[2],
		Port: port,
	}
}
```