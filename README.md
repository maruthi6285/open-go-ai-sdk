pen Go AI SDK
Open Go AI SDK is a community-maintained fork of the official OpenAI Go SDK.

This repository is a place to evaluate, document, and develop proposed improvements for Go applications that integrate with the OpenAI API. It currently inherits the upstream SDK implementation; features or changes should be considered part of this fork only after they have been implemented, tested, and documented here.
Project status: Experimental fork. This repository is not an official OpenAI project and is not affiliated with or endorsed by OpenAI.

Project goals
The goals for this fork are to:
- Maintain a clear, reliable Go developer experience.
- Add practical integration examples and implementation guidance.
- Improve tests, documentation, and developer tooling where useful.
- Review compatibility, error handling, and operational concerns.
- Welcome constructive feedback and contributions from the Go community.
These are project goals, not claims that all of the work has already been completed.
Upstream project and attribution
This project is derived from openai/openai-go. The upstream project remains the authoritative source for the original SDK, its API coverage, release history, and compatibility guidance.
- Upstream repository: https://github.com/openai/openai-go
- Upstream documentation: https://platform.openai.com/docs
- API reference: https://pkg.go.dev/github.com/openai/openai-go/v4
- Upstream changelog: [CHANGELOG.md](CHANGELOG.md)
- Upstream migration guide: [MIGRATION_4.0.0.md](docs/MIGRATION_4.0.0.md)
Original copyright notices, license terms, and attribution must be retained. See LICENSE and the notices in the source files.
Installation and compatibility
The code in this fork currently retains the upstream Go module path:
import (
    "github.com/openai/openai-go/v4"
)
The module path and published package identity have not been changed by renaming this GitHub repository. Do not assume that github.com/maruthi6285/open-go-ai-sdk is an installable Go module.

For the upstream SDK's current installation instructions and supported Go versions, consult the upstream README and [Go version support policy](GO_VERSION_POLICY.md). Check the repository's go.mod before selecting a Go toolchain.
Basic usage
The following example illustrates the upstream Responses API. It uses the SDK's existing package and API names; it is not a newly implemented feature of this fork.
package main

import (
    "context"
    "fmt"
    "log"

    openai "github.com/openai/openai-go/v4"
    "github.com/openai/openai-go/v4/option"
    "github.com/openai/openai-go/v4/responses"
)

func main() {
    client := openai.NewClient(
        option.WithAPIKey("YOUR_OPENAI_API_KEY"),
    )

    response, err := client.Responses.New(
        context.Background(),
        responses.ResponseNewParams{
            Model: openai.ChatModelGPT6_2Sol,
            Input: responses.ResponseNewParamsInputUnion{
                OfString: openai.String("Write a short explanation of Go interfaces."),
            },
        },
    )
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println(response.OutputText())
}
For production applications, load API credentials from an environment variable or a secret manager rather than hard-coding them. The SDK uses OPENAI_API_KEY by default when no explicit API key option is supplied.
Documentation
The inherited SDK documentation remains applicable unless this fork explicitly changes the relevant implementation.
- [Full API reference in this repository](api.md)
- [Examples](examples/)
- [Go version support policy](GO_VERSION_POLICY.md)
- [Changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)
- [Contribution guidelines](CONTRIBUTING.md)
For API behavior and service features, always verify against the official OpenAI API documentation.
Development principles
Proposed changes should follow these principles:
1. Correctness first: changes must preserve documented behavior or clearly explain intentional differences.
2. Tests: bug fixes and new behavior should include focused automated tests.
3. Compatibility: public API changes must document their impact and migration path.
4. Security: never commit API keys, credentials, personal data, or production secrets.
5. Documentation: user-visible behavior must be documented with accurate examples.
6. Traceability: distinguish inherited upstream code from changes introduced in this fork.
No compatibility, performance, security, or feature claim should be made without evidence from code, tests, or reproducible measurements.
Contributing
Before opening an issue or proposing a change:
1. Check whether the issue also exists in the upstream repository.
2. Review the upstream contribution guidance and this repository's contribution notes.
3. Provide a minimal reproduction for bug reports.
4. Include tests for behavior changes.
5. Explain the motivation, scope, compatibility impact, and validation performed.
Because this repository is a fork, changes made here do not automatically become changes to the upstream SDK. Upstream contributions must follow the upstream project's current contribution process and acceptance policy.
License
This repository retains the licensing and copyright notices of the upstream project. See LICENSE for the applicable terms. Any independently authored additions must be clearly identified and distributed in accordance with the applicable license.
