<p>Welcome to the <strong>Movie App</strong>, a simple yet functional Android application designed to fetch and display a list of popular movies using the TMDb API. This project demonstrates a multi-module architecture in Kotlin with a focus on modern Android development practices, such as Jetpack Compose, Dagger/Hilt for Dependency Injection, Retrofit for network communication, and Paging for handling large datasets. The app has a clean and responsive UI, optimized for both portrait and landscape modes.</p>

<h2>Key Features:</h2>

<ul>
    <li><strong>Movie List:</strong> The default screen on launch shows a scrollable list of popular movies with titles, images, and a favorite icon. The list supports infinite scrolling using Paging.</li>
    <li><strong>Movie Detail:</strong> Selecting a movie takes you to a detailed view with additional information about the movie, such as the original title, release date, and language. Movies can be marked as favorites, and these preferences are saved even after the app is relaunched.</li>
    <li><strong>Settings Screen:</strong> This screen allows users to switch between different themes—Light, Dark, or System default—providing flexibility to match the app’s appearance to the user’s preference.</li>
    <li><strong>Info Screen:</strong> Displays app version, developer information, and device details.</li>
</ul>

<h2>Technical Overview:</h2>

<ul>
    <li><strong>Kotlin & Jetpack Compose:</strong> The app is built using Jetpack Compose, offering a modern UI development framework for a responsive and declarative UI experience.</li>
    <li><strong>Multi-Module Architecture:</strong> The project is organized into different modules for App, Core, and Feature, improving code organization, maintainability, and scalability.</li>
    <li><strong>Dagger/Hilt:</strong> Dependency injection is handled using Dagger/Hilt, ensuring better management of app components and reducing boilerplate code.</li>
    <li><strong>Paging:</strong> Efficient handling of large lists of movies with Paging 3, ensuring smooth scrolling without loading delays.</li>
    <li><strong>Retrofit:</strong> The app interacts with the TMDb API through Retrofit, a powerful and flexible library for making network requests.</li>
    <li><strong>Offline Support:</strong> The app caches data locally by using Room DB, allowing users to access their favorite movies even when they’re offline.</li>
</ul>

<h2>User Experience:</h2>

<ul>
    <li>The app is designed to be intuitive and aesthetically pleasing, ensuring a smooth user experience. With a focus on responsiveness, the app adjusts seamlessly to different screen sizes and orientations.</li>
    <li><strong>Crash-Free:</strong> The app is built to handle edge cases gracefully, ensuring a stable and reliable experience.</li>
</ul>
<table>
  <tr>
    <td>
      <a href="https://github.com/user-attachments/assets/2babed05-fdab-41c5-9e81-8a9d5bbba60d">
        <img src="https://github.com/user-attachments/assets/2babed05-fdab-41c5-9e81-8a9d5bbba60d" alt="Screenshot_20240919_165235" width="300"/>
      </a>
    </td>
    <td>
      <a href="https://github.com/user-attachments/assets/c4c4b7c5-3596-4f2a-a889-6b69503d4211">
        <img src="https://github.com/user-attachments/assets/c4c4b7c5-3596-4f2a-a889-6b69503d4211" alt="Screenshot_20240919_165157" width="300"/>
      </a>
    </td>

  </tr>
  <tr>
    <td>
      <a href="https://github.com/user-attachments/assets/b47282ab-a03b-4340-97b4-d82f5889f221">
        <img src="https://github.com/user-attachments/assets/b47282ab-a03b-4340-97b4-d82f5889f221" alt="Screenshot_20240919_165245" width="300"/>
      </a>
    </td>
    <td>
      <a href="https://github.com/user-attachments/assets/ca085848-26cf-4d90-8dcd-99293fb934e0">
        <img src="https://github.com/user-attachments/assets/ca085848-26cf-4d90-8dcd-99293fb934e0" alt="Screenshot_20240919_165310" width="300"/>
      </a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/user-attachments/assets/9d2cf497-e181-403b-933e-1fffd8e0a172">
        <img src="https://github.com/user-attachments/assets/9d2cf497-e181-403b-933e-1fffd8e0a172" alt="Screenshot_20240919_165257" width="300"/>
      </a>
    </td>
  </tr>
</table>

This app is a showcase of my skills in modern Android development, demonstrating efficient use of Compose, Paging, and Dependency Injection while providing a smooth and enjoyable user experience.

Feel free to explore the code and run the app.