# imgbb-rs

A comprehensive and flexible [ImgBB](https://imgbb.com/) API client for Rust

[![Crates.io](https://img.shields.io/crates/v/imgbb.svg)](https://crates.io/crates/imgbb)
[![Docs.rs](https://docs.rs/imgbb/badge.svg)](https://docs.rs/imgbb)

## Features

- Upload images using file path, bytes, or base64 encoded strings
- Customize uploads with name, title, expiration time, and album ID
- Delete images
- Robust error handling with specialized error types
- Builder pattern for flexible configuration
- Custom timeout settings
- Custom user agent support
- TLS feature options: native-tls (default) or rustls-tls
- Use your own reqwest client with custom configuration

## Getting Started

1. [Register/Log in to ImgBB](https://imgbb.com/login)
2. [Obtain the API Key](https://api.imgbb.com)
3. Add imgbb to your project dependencies:

```toml
[dependencies]
imgbb = "1.5.0"
```

## Usage Examples

### Simple Upload

```rust
use imgbb::ImgBB;
use tokio;

#[tokio::main]
async fn main() -> Result<(), imgbb::Error> {
    // Initialize with your API key
    let imgbb = ImgBB::new("YOUR_API_KEY");

    // Upload an image file
    let response = imgbb.upload_file("path/to/image.jpg").await?;
    
    // Print the image URL
    println!("Uploaded image URL: {}", response.data.unwrap().url.unwrap());
    
    Ok(())
}
```

### Advanced Upload with Builder Pattern

```rust
use imgbb::ImgBB;
use std::time::Duration;
use tokio;

#[tokio::main]
async fn main() -> Result<(), imgbb::Error> {
    // Initialize with custom configuration
    let imgbb = ImgBB::builder("YOUR_API_KEY")
        .timeout(Duration::from_secs(30))
        .user_agent("MyApp/1.0")
        .build()?;
        
    // Create an upload with additional options
    let response = imgbb.upload_builder()
        .file("path/to/image.jpg")?
        .name("my_custom_name")
        .title("My Image Title")
        .expiration(86400) // 24 hours
        .album("album_id")
        .upload()
        .await?;
        
    // Print image details
    let data = response.data.unwrap();
    println!("Image ID: {}", data.id.unwrap());
    println!("Image URL: {}", data.url.unwrap());
    println!("Delete URL: {}", data.delete_url.unwrap());
    
    Ok(())
}
```

### Error Handling

```rust
use imgbb::{ImgBB, Error};
use tokio;

#[tokio::main]
async fn main() {
    let imgbb = ImgBB::new("YOUR_API_KEY");
    
    match imgbb.upload_file("path/to/image.jpg").await {
        Ok(response) => {
            println!("Upload successful!");
            println!("URL: {}", response.data.unwrap().url.unwrap());
        },
        Err(Error::InvalidApiKey) => {
            eprintln!("Your API key is invalid");
        },
        Err(Error::ImageTooLarge) => {
            eprintln!("Image exceeds the maximum size limit");
        },
        Err(Error::RateLimitExceeded) => {
            eprintln!("Rate limit exceeded, please wait and try again");
        },
        Err(e) => {
            eprintln!("Upload failed: {}", e);
        }
    }
}
```

### Deleting Images

```rust
use imgbb::ImgBB;
use tokio;

#[tokio::main]
async fn main() -> Result<(), imgbb::Error> {
    let imgbb = ImgBB::new("YOUR_API_KEY");
    
    // First upload an image
    let response = imgbb.upload_file("path/to/image.jpg").await?;
    
    // Get the delete URL
    let delete_url = response.data.unwrap().delete_url.unwrap();
    println!("Delete URL: {}", delete_url);
    
    // Delete the image
    imgbb.delete(delete_url).await?;
    println!("Image deleted successfully");
    
    Ok(())
}
```

## Advanced Configuration

### TLS Options

The default features are `blocking` and `native-tls`. To use rustls without linking the system TLS library:

```toml
[dependencies]
imgbb = { version = "1.5.0", default-features = false, features = ["rustls-tls"] }
```

Since 1.5.0, `default-features = false` turns off TLS as well, so you must choose `rustls-tls` or `native-tls` to make HTTPS requests. Add `blocking` if you also need reqwest's blocking API.

### Custom reqwest Client

You can provide your own preconfigured reqwest client for more control over network settings:

```rust
use imgbb::ImgBB;
use reqwest::Client;
use std::time::Duration;

// Create a custom reqwest client
let client = Client::builder()
    .timeout(Duration::from_secs(30))
    .user_agent("MyApp/1.0")
    .https_only(true)
    .pool_max_idle_per_host(10)
    .build()
    .unwrap();

// Use with direct constructor
let imgbb = ImgBB::new_with_client("YOUR_API_KEY", client.clone());

// Or use with builder pattern
let imgbb = ImgBB::builder("YOUR_API_KEY")
    .client(client)
    .build()
    .unwrap();
```

### Timeout Configuration

```rust
use imgbb::ImgBB;
use std::time::Duration;

// Create a client with a 10-second timeout
let imgbb = ImgBB::builder("YOUR_API_KEY")
    .timeout(Duration::from_secs(10))
    .build()
    .unwrap();
```

## API Reference

For complete API documentation, see [docs.rs/imgbb](https://docs.rs/imgbb)

## License

imgbb-rs is licensed under the [GNU GPL v3.0](./LICENSE)
