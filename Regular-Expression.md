## The syntax of the features of this plugin

Behind the scenes, we are using a RegEx, which permits several different syntaxes.

### Regex for ##From
`/##From\s*:\s*(["']?(?'last'[\w.\-\\' ]+)[, ]\s*(?'first'[\w+.\-\\' ]+))?.*?(?'email'[\w_.+\-]+@[\w\-]+\.[\w\-.]+)?\W*$/imu`

### Regex for ##CC
`/##CC\s*:\s*([_a-z0-9-\\* ]+)$/imu`