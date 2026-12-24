                          HStack(spacing: 14) {
                              Button { if count > 0 { count -= 1 } } label: {
                                  Image(systemName: "minus")
                                      .frame(width: 78, height: 78)
                                      .background(.white.opacity(0.12), in: Circle())
                              }
                              .accessibilityLabel("Уменьшить")
                              .disabled(count == 0)
                              Button { if count < Int.max { count += 1 } } label: {
                                  Image(systemName: "plus")
                                      .frame(maxWidth: .infinity, minHeight: 78)
                                      .foregroundStyle(.black)
                                      .background(Color.mint, in: Capsule())
                              }
                              .accessibilityLabel("Увеличить")
                          }
                          .font(.title.bold())
                      }
                      .buttonStyle(.plain)
                      .padding(24)
                  }
                  .preferredColorScheme(.dark)
                  .alert("Обнулить счётчик?", isPresented: $confirmReset) {
                      Button("Отмена", role: .cancel) {}
                      Button("Обнулить", role: .destructive) { count = 0 }
                  }
              }
          }
          SWIFT

          cat > "$app/Info.plist" <<'PLIST'
          <?xml version="1.0" encoding="UTF-8"?>
          <plist version="1.0"><dict>
            <key>CFBundleDevelopmentRegion</key><string>ru</string>
            <key>CFBundleExecutable</key><string>Pocket</string>
            <key>CFBundleIdentifier</key><string>app.pocketdemo.personalcount</string>
            <key>CFBundleInfoDictionaryVersion</key><string>6.0</string>
            <key>CFBundleName</key><string>Pocket</string>
            <key>CFBundleDisplayName</key><string>Счётчик</string>
            <key>CFBundlePackageType</key><string>APPL</string>
            <key>CFBundleShortVersionString</key><string>1.0</string>
            <key>CFBundleVersion</key><string>1</string>
            <key>CFBundleSupportedPlatforms</key><array><string>iPhoneOS</string></array>
            <key>MinimumOSVersion</key><string>16.0</string>
            <key>LSRequiresIPhoneOS</key><true/>
            <key>UIDeviceFamily</key><array><integer>1</integer></array>
            <key>UILaunchScreen</key><dict/>
            <key>UISupportedInterfaceOrientations</key>
            <array><string>UIInterfaceOrientationPortrait</string></array>
          </dict></plist>
          PLIST
          plutil -lint "$app/Info.plist"
          sdk="$(xcrun --sdk iphoneos --show-sdk-path)"
          xcrun --sdk iphoneos swiftc -parse-as-library -swift-version 5 -O \
            -target arm64-apple-ios16.0 -sdk "$sdk" Pocket.swift -o "$app/Pocket"
          test -x "$app/Pocket"
          xcrun lipo "$app/Pocket" -verify_arch arm64
          zip -qr Pocket.ipa Payload
          unzip -t Pocket.ipa
      - name: Save IPA for local signing
        uses: actions/upload-artifact@v7
        with:
          name: Pocket-iPhone
          path: Pocket.ipa
          if-no-files-found: error
          retention-days: 3
